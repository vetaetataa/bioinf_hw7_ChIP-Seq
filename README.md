# bioinf_hw6_ChIP-Seq

Основной задачей является провести итерации выравнивания и других операуий для получения пиков гистоновых меток и сравнить с результатами пиков представленных в рамках конкретного эксперимента в проекте ENCODE. ChIP-seq (Chromatin Immunoprecipitation + Sequencing) позволяет найти участки генома, где присутствует конкретная гистоновая модификация. Иммунопреципитируем хроматин с антителом к нужной метке → секвенируем → выравниваем риды на геном → ищем пики.

| Выбранная метка           | H3K9me3 \
| Выбранный эксперимент     | ENCSR451MJX \
| Выбранная клеточная линия | A549 \
| Выбранные реплики (2/2)   | ENCFF410QJG and ENCFF705BEQ \
| Выбранный контроль        | ENCFF612KDN 

Большинство пакетов будут загружены через condo

### Скачиваем последовательности и распаковываем архив
    ChIP-seq на гистоновой метке \
    !wget https://www.encodeproject.org/files/ENCFF410QJG/@@download/ENCFF410QJG.fastq.gz \
    !wget https://www.encodeproject.org/files/ENCFF705BEQ/@@download/ENCFF705BEQ.fastq.gz \
    ChIP-seq контроль \
    !wget https://www.encodeproject.org/files/ENCFF612KDN/@@download/ENCFF612KDN.fastq.gz \
    !gzip -d /content/ENCFF410QJG.fastq.gz /content/ENCFF705BEQ.fastq.gz /content/ENCFF612KDN.fastq.gz 

#### FASTqc анализ 
    !./FastQC/fastqc /content/ENCFF410QJG.fastq
    !./FastQC/fastqc /content/ENCFF705BEQ.fastq
    !./FastQC/fastqc /content/ENCFF612KDN.fastq

Перед тем как приступать к подрезанию чтений, проверяем отчеты fastqс. 
| Measure                         | Value              | Value2 (control)   |Value3
|---------------------------------|--------------------|--------------------|--------------------
| Filename                        | ENCFF705BEQ.fastq  | ENCFF612KDN.fastq | ENCFF410QJG.fastq
| File type                       | Conventional base calls | Conventional base calls | Conventional base calls
| Encoding                        | Sanger / Illumina 1.9 | Sanger / Illumina 1.9 | Sanger / Illumina 1.9
| Total Sequences                 | 44836448           | 20663767                | 25569991
| Sequences flagged as poor quality | 0               | 0                      | 0
| Sequence length                 | 51                 | 51                    | 51
| %GC                             | 40                 | 40                    | 40

Sequences flagged as poor quality по нулям, что уже хорошо, но нужно посмотреть на другие данные \
В отчете по адаптерам у всех трех образцов по нулям
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/1704a1e5-ad5a-46f0-8610-c6d7a0b67c66" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/e9d39079-cec3-45de-9518-fb109437c537" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/3d771a82-9b46-45ed-bde5-df9e924a8900" />
На графиках Per base sequence content нет сильных перекосов и резких скачков

| <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/6ca1db51-3e4a-46dd-89d0-b13ad93e5878" /> | <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/084ede95-657b-4b6d-a9c1-67cb6adba0db" /> | <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/fd00fed0-f51f-499b-b512-565259b50dab" />
| :---: | :---: | :---: |
| BEQ | KDN (control) | QJG |

Графики Sequence length distribution на всех трех образцах одинаковые с ровным распределение на 52bp \
На графиках Per base sequence quality качество падает всего на 1-2 балла на 3' конце, нет резких дропов и изменений, качество для всех трех образцов сохраняется на уровне от 32 до 36. При качестве выше 30 это около 1 ошибки на 1000 чтений, что является примером эталонного качества чтений. \
На основе анализа отчетов fastqc подрезания делать не буду, так как образцы высокого качества. 

#### Выравнивание на хромосому

    !wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/chromosomes/chr14.fa.gz
    !gzip -d chr14.fa.gz
    
    %%time
    !bowtie2  -p 2 \
              -x chromosome_index \
              -U ENCFF410QJG.fastq \
              -S bowtie2_res_new/res_QJG2.sam
    
    %%time
    !bowtie2  -p 2 \
              -x chromosome_index \
              -U ENCFF705BEQ.fastq \
              -S bowtie2_res_new/res_BEQ2.sam
    
    %%time
    !bowtie2  -p 2 \
              -x chromosome_index \
              -U ENCFF612KDN.fastq \
              -S bowtie2_res_new/res_KDN2.sam

Для выравнивания на хромосому была выбрана chr14. \
В результате выравнивания были полученя 3 файла sam (которые далее были преобразованы в bam) и следующие результаты выравнивания
| QJG                                            | BEQ                                         | KDN (control)                               |
| ---------------------------------------------- | --------------------------------------------|---------------------------------------------|
| 25569991 reads; of these:                      | 44836448 reads; of these:                   | 20663767 reads; of these:                   |
|   25569991 (100.00%) were unpaired; of these:  |  44836448 (100.00%) were unpaired; of these:|  20663767 (100.00%) were unpaired; of these:|
|     19785631 (77.38%) aligned 0 times          |    34589983 (77.15%) aligned 0 times        |    17234392 (83.40%) aligned 0 times        |
|     1264693 (4.95%) aligned exactly 1 time     |    2235597 (4.99%) aligned exactly 1 time   |    906772 (4.39%) aligned exactly 1 time    |
|     4519667 (17.68%) aligned >1 times          |    8010868 (17.87%) aligned >1 times        |    2522603 (12.21%) aligned >1 times        |
| 22.62% overall alignment rate                  | 22.85% overall alignment rate               |16.60% overall alignment rate                |

Низкий процент выравнивания обусловлен тем, что индекс построен только для одной хромосомы (chr14), тогда как риды происходят из всего генома. \
Однако 14-я хромосома составляет 3-4% от всего генома, однако учитывая что мы работаем с ChID-seq, не ожидалось увидеть близкий к этому уровень выравнивания.
Для ChIP-seq данные распределены неравномерно и обогащены в специфических регионах, что объясняет наблюдаемый уровень выравнивания (16–23%).Риды онцентрируются в активных регионах, генах и пиках. 

#### Filter out blacklisted regions
Скачиваем hg38-blacklist.v2.bed.gz, так как мы работаем с hg38 \
Blacklisted regions - это участки генома (центромеры, теломеры, повторы и тд), которые артефактно накапливают риды в любом ChIP-seq независимо от антитела. ENCODE публикует готовые BED-файлы с блеклистед регионами для hg38. \
без этого шага MACS2 найдёт "пики" в центромерах и это может быть не биологическим сигналом, потому что это может быть артефактом картирования.

    !wget https://github.com/Boyle-Lab/Blacklist/raw/master/lists/hg38-blacklist.v2.bed.gz
    !gzip -d hg38-blacklist.v2.bed.gz
    
    !bedtools intersect -v -abam bowtie2_res_new/res_KDN2.bam -b hg38-blacklist.v2.bed \
        > bowtie2_res_new/res_KDN2_filtered.bam
    !bedtools intersect -v -abam bowtie2_res_new/res_BEQ2.bam -b hg38-blacklist.v2.bed \
        > bowtie2_res_new/res_BEQ2_filtered.bam
    !bedtools intersect -v -abam bowtie2_res_new/res_QJG2.bam -b hg38-blacklist.v2.bed \
        > bowtie2_res_new/res_QJG2_filtered.bam

#### Удаляем PCR реплики через picard removeduplicates
Перед тем как удалить дубликаты пцр, необходимо отсортировать образцы по координатам

    !samtools sort -o bowtie2_res_new/res_QJG2_sorted.bam \
                   bowtie2_res_new/res_QJG2_filtered.bam
                   #так для трех образцов

После удаляем дубликаты и получаем 3 итоговых для выявления пиков файла .dedub

    !picard MarkDuplicates \
        I=bowtie2_res_new/res_QJG2_sorted.bam \
        O=bowtie2_res_new/res_QJG2_dedup.bam \
        M=bowtie2_res_new/res_QJG2_dup_metrics.txt \
        REMOVE_DUPLICATES=true
    !samtools index bowtie2_res_new/res_QJG2_dedup.bam
    
    !picard MarkDuplicates \
        I=bowtie2_res_new/res_BEQ2_sorted.bam \
        O=bowtie2_res_new/res_BEQ2_dedup.bam \
        M=bowtie2_res_new/res_BEQ2_dup_metrics.txt \
        REMOVE_DUPLICATES=true
    !samtools index bowtie2_res_new/res_BEQ2_dedup.bam
    
    !picard MarkDuplicates \
        I=bowtie2_res_new/res_KDN2_sorted.bam \
        O=bowtie2_res_new/res_KDN2_dedup.bam \
        M=bowtie2_res_new/res_KDN2_dup_metrics.txt \
        REMOVE_DUPLICATES=true
    !samtools index bowtie2_res_new/res_KDN2_dedup.bam




