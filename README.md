# bioinf_hw6_ChIP-Seq

ссылка на колаб: https://colab.research.google.com/drive/1xKcd0MQm0ImnB4Sez02146c7zZCVS9tv?usp=sharing 
весь код использованный на r вставлен в readme

Основной задачей является провести итерации выравнивания и других операуий для получения пиков гистоновых меток и сравнить с результатами пиков представленных в рамках конкретного эксперимента в проекте ENCODE. ChIP-seq (Chromatin Immunoprecipitation + Sequencing) позволяет найти участки генома, где присутствует конкретная гистоновая модификация. Иммунопреципитируем хроматин с антителом к нужной метке → секвенируем → выравниваем риды на геном → ищем пики.

| Выбранная метка           | H3K9me3 \
| Выбранный эксперимент     | ENCSR451MJX \
| Выбранная клеточная линия | A549 \
| Выбранные реплики (2/2)   | ENCFF410QJG and ENCFF705BEQ \
| Выбранный контроль        | ENCFF612KDN 

Клеточная линия A549 представляет собой тип эпителиальных клеток альвеол человека, которые относятся к немелкоклеточному раку легких (НМРЛ), в частности, к аденокарциноме
В данном эксперименте A549 cell line was treated with 100 nM dexamethasone for 12 hours.
В пайплйине изъятия данные о человеке не указаны (или не увидела)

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

    После файлы были переформатированы в bam (3 файла прикреплены в папке data в формате res_XXX.bam)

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
Перед тем как удалить дубликаты пцр, необходимо отсортировать образцы по координатам. В аутпуте получаем 3 файла ф ормате res_ХХХ_sorted.bam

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

#### Peak calling
Теперь файлы готовы для того, чтобы прогнать через macs2 и получить файлы с пиками. \
-t анализируемая реплика
-с конрольный образец 

    !macs2 callpeak --broad -t bowtie2_res_new/res_QJG_filtered.sam \
        -c bowtie2_res_new/res_KDN_filtered.sam \
     	  -f SAM \
    	  --outdir bowtie2_res_new
    !macs2 callpeak --broad -t bowtie2_res_new/res_BEQ_filtered.sam \
        -c bowtie2_res_new/res_KDN_filtered.sam \
     	  -f SAM \
    	  --outdir bowtie2_res_new
В аутпуте получаем по 4 файла на реплику: NA_model.r, NA_peaks.broadPeak, NA_peaks.gappedPeak, NA_peaks.xsl.

    !wc -l *.broadPeak
    ---------------------------
    3986 NA_peaks_BEQ.broadPeak
    5327 NA_peaks_QJG.broadPeak

Для получения графиков пиков буду использовать файлы с r скриптом для каждой из реплик. \
Для BEQ:
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/8a2d0ed9-387b-4693-9629-3f5640369a58" />
Для QJG:
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/2fe8cc66-ab27-4f40-ab12-f1b2c3ff116c" />


#### Сравнение результатов 
Для сравнения результатов необходимо скачать bed файлы для каждой из реплик. Качаем для 2-й и 3-й.
<img width="600" height="80" alt="image" src="https://github.com/user-attachments/assets/c5c1aea1-96d9-4621-9a1d-4311506f5993" />
ENCFF314NWK.bed.gz - для BEQ \
ENCFF549JUT.bed.gz - для QJG

Через interevene не получилось, сделала через r и пакет VennDiagram and GenomicRanges

    library(GenomicRanges)
    bed1 <- read.table("ENCFF549JUT.bed.gz", header = FALSE)
    bed2 <- read.table("NA_peaks_QJG.broadPeak", header = FALSE)
    gr1 <- GRanges(seqnames = bed1$V1,
                   ranges = IRanges(start = bed1$V2, end = bed1$V3))
    gr2 <- GRanges(seqnames = bed2$V1,
                   ranges = IRanges(start = bed2$V2, end = bed2$V3))
    overlaps <- findOverlaps(gr1, gr2)
    common <- length(unique(queryHits(overlaps)))
    only1 <- length(gr1) - common
    only2 <- length(gr2) - common
    library(VennDiagram)
    venn.diagram(
      x = list(
        ENCODE = 1:length(gr1),
        My_peaks = 1:length(gr2)
      ),
      category.names = c("ENCODE", "My_peaks"),
      filename = "venn_QJG2.png"
    )

    library(GenomicRanges)
    bed1 <- read.table("ENCFF314NWK.bed.gz", header = FALSE)
    bed2 <- read.table("NA_peaks_BEQ.broadPeak", header = FALSE)
    gr1 <- GRanges(seqnames = bed1$V1,
                   ranges = IRanges(start = bed1$V2, end = bed1$V3))
    gr2 <- GRanges(seqnames = bed2$V1,
                   ranges = IRanges(start = bed2$V2, end = bed2$V3))
    overlaps <- findOverlaps(gr1, gr2)
    common <- length(unique(queryHits(overlaps)))
    only1 <- length(gr1) - common
    only2 <- length(gr2) - common
    library(VennDiagram)
    venn.diagram(
          x = list(
            ENCODE = 1:length(gr1),
            My_peaks = 1:length(gr2)
          ),
          category.names = c("ENCODE", "My_peaks"),
          filename = "venn_BEQ.png"
        )

В аутпуте получились следующие диаграммы Венна:
|<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/341fca86-f962-42cc-afef-7891655a8524" />|<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/30e94367-99d7-4922-85e9-ec6c7e29a305" />|
|-------------|-----------|
| QJG | BEQ|

Несмотря на то, что в обоих случаях использовались broadPeak-аннотации, пики из базы ENCODE оказались значительно шире и многочисленнее. Это объясняется тем, что данные ENCODE получены при более глубоком секвенировании и с использованием оптимизированных и более длинныз пайплайнов, что позволяет выявлять протяжённые домены обогащения сигнала. \
Плюсом к этому в данном анализе выравнивание проводилось только на одну хромосому, что привело к потере части ридов и искажению оценки фонового сигнала. Это особенно критично для метки H3K9me3, которая формирует широкие домены гетерохроматина и требует анализа в масштабе всего генома. В результате широкие домены были фрагментированы на более узкие участки, что привело к уменьшению длины пиков. \
Наиболее высокие пики отобразились и заметчились, остальные были упущены. 


### Бонусная часть 1
Скачиваем bigwig файлы для каждой из реплики (все на h38)

|ENCFF248TFX bigWig | fold change over control |	2 | QJG|
|-------------------|--------------------------|------|----|
|ENCFF123TXS bigWig | fold change over control |	3 | BEQ|

После того как скачали построим матрицы ngsplot при помощи deeptools. Перед этим скачиваем файл с аннотацией (h38)

    !wget https://hgdownload-test.gi.ucsc.edu/goldenPath/hg38/bigZips/genes/hg38.knownGene.gtf.gz
    !zcat hg38.knownGene.gtf.gz | awk '$3 == "transcript"' | grep "^chr" > genes_only.gtf
    ----------------------------------------------------------------------------------------------
    %%time
    !computeMatrix scale-regions \
     -S ENCFF248TFX.bigWig \
     -R genes_only.gtf \
     -out matrix_QJG.tab.gz \
     -a 2000 -b 2000 \
     --regionBodyLength 4000 \
     --skipZeros \
     --missingDataAsZero \
     --bin 50

     %%time
    !computeMatrix scale-regions \
     -S ENCFF248TXS.bigWig \
     -R genes_only.gtf \
     -out matrix_BEQ.tab.gz \
     -a 2000 -b 2000 \
     --regionBodyLength 4000 \
     --skipZeros \
     --missingDataAsZero \
     --bin 50

    !plotHeatmap \
     -m matrix_BEQ.tab.gz \
     -out result_BEQ.png \
     --colorMap YlGnBu \
     --regionsLabel 'genes' \
     --heatmapHeight 15 \
     --plotTitle 'ngs_plot' &
    
     !plotHeatmap \
     -m matrix_QJG.tab.gz \
     -out result_QJG.png \
     --colorMap YlGnBu \
     --regionsLabel 'genes' \
     --heatmapHeight 15 \
     --plotTitle 'ngs_plot' &
В результате получилось 2 графика. На генерацию каждого ушло по 2,5 часа. 
|<img width="168" height="655" alt="image" src="https://github.com/user-attachments/assets/61422a67-4488-4a28-a9f4-13e3ed37e627" />| <img width="193" height="656" alt="image" src="https://github.com/user-attachments/assets/3edf646a-a135-49d0-84c4-21c39f75f718" />|<img width="559" height="586" alt="image" src="https://github.com/user-attachments/assets/3f01bc4d-f681-40de-b5d0-1b7d22fb8ad2" />|
|----|---|----|
| QJG | BEQ| эталон |

Триметилирование лизина 9 гистона H3 является репрессирующей транскрипцию меткой. В начале видно явное истощение сигнала H3K9me3 на TSS, получается что метка отсуствует на промоторах. H3K9me3 обычно находится в телах неактивных генов или межгенных регионах. Если бы была активирующая метка, то не было бы провала на зоне TSS, был бы острый пик. 

### Бонусная часть 2 
Посмотрим сколько пиков сошлись между двумя репликами.

    !bedtools intersect \
        -a NA_peaks_BEQ.broadPeak \
        -b NA_peaks_QJG.broadPeak \
        -u > reproducible_peaks.bed
    
    !wc -l reproducible_peaks.bed

3365 пиков сошлись!

    bed <- read.table("reproducible_peaks.bed", header = FALSE)
    bed$length <- bed$V3 - bed$V2
    bed$length_bin <- cut(bed$length,
                          breaks = c(0, 1000, 5000, 10000, 50000, Inf))
    len_counts <- as.data.frame(table(bed$length_bin))
    ggplot(len_counts, aes(x = Var1, y = Freq)) +
      geom_bar(stat = "identity") +
      theme_minimal() +
      labs(
        title = "Peak length distribution",
        x = "Length bins",
        y = "Count"
      )
<img width="300" height="350" alt="Screenshot 2026-04-26 at 23 28 41" src="https://github.com/user-attachments/assets/a50873f8-6626-48fc-8515-f43af95ba28c" />

    BiocManager::install(c(
      "ChIPseeker",
      "GenomicRanges",
      "TxDb.Hsapiens.UCSC.hg38.knownGene",
      "org.Hs.eg.db"
    ))
    library(ChIPseeker)
    library(GenomicRanges)
    library(TxDb.Hsapiens.UCSC.hg38.knownGene)
    library(org.Hs.eg.db)
    peak <- readPeakFile("reproducible_peaks.bed")
    peakAnno <- annotatePeak(
      peak,
      TxDb = TxDb.Hsapiens.UCSC.hg38.knownGene,
      tssRegion = c(-3000, 3000),
      annoDb = "org.Hs.eg.db",
      verbose = FALSE
    )
    plotAnnoPie(peakAnno)
    plotAnnoBar(peakAnno)
    
|<img width="300" height="230" alt="image" src="https://github.com/user-attachments/assets/7176ebd5-9f00-4aaa-8198-816ba47ff224" />|<img width="230" height="200" alt="image" src="https://github.com/user-attachments/assets/ff15b727-3e86-46a4-8ac0-c9a4cc863194" />|
|---|---|
|piechart|barchart|

Основная часть пиков - в интронах и межгенных регионах, 90% пиков в зоне вне промотеров. Это значит что сигнал не связан с активной транскрипцией, что оответствует ожидаемому профилю для гистоновой метки H3K9me3, ассоциированной с гетерохроматином и репрессией транскрипции. Полученные результаты свидетельствуют о корректности проведённого анализа и биологической согласованности данных.
