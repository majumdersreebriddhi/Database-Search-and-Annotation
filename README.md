# Database Search and Annotation

## 1. Project Overview

This project focuses on identifying and annotating a DNA sequence using the NCBI BLAST database.

The human Hemoglobin Subunit Beta (HBB) gene was selected for nucleotide sequence analysis.

## 2. Objective

- To search a DNA sequence in a public biological database.
- To identify similar sequences using BLAST.
- To analyse the best matching sequences.
- To prepare an annotation table based on BLAST results.

## 3. Tools and Database Used

- **Database:** NCBI Nucleotide Collection (nr/nt)
- **Tool:** NCBI BLAST
- **Program:** BLASTN
- **Sequence type:** DNA
- **Organism:** Homo sapiens
- **Gene:** Hemoglobin Subunit Beta (HBB)

## 4. Methodology

1. Obtained the human HBB DNA sequence from the NCBI database.
2. Copied the sequence in FASTA format.
3. Opened the NCBI BLAST website.
4. Selected the BLASTN program.
5. Submitted the DNA sequence for similarity searching.
6. Examined the significant sequence matches.
7. Selected the top five matches.
8. Recorded the query coverage, percentage identity, E-value and maximum score.
9. Prepared an annotation table using Microsoft Excel.

## 5. Results

The BLAST search identified several matching sequences belonging to Homo sapiens.

The top five matches showed the following results:

| Parameter | Result |
|---|---|
| Query Coverage | 100% |
| Percentage Identity | 100% |
| E-value | 0.0 |
| Maximum Score | 2901 |

## 6. Result Interpretation

The results showed that the query sequence matched the selected human HBB sequences with 100% identity across the aligned region.

The E-value of 0.0 indicates highly significant sequence matches.

The matches included different human population sample labels, such as Yoruba and Mandenka.

## 7. Conclusion

The project successfully demonstrated the use of NCBI BLASTN for DNA sequence similarity searching and annotation.

The analysis identified highly similar human HBB gene sequences and demonstrated how bioinformatics tools can be used to compare and interpret biological sequences.

## 8. Project Files

- `query_sequence.fasta` – Query DNA sequence.
- `annotation_table.xlsx` – Annotation table of the top five matches.
- `blast_results.txt` – BLAST search output.
- `interpretation.txt` – Interpretation of the results.
- `search_parameters.txt` – Search settings and parameters.
- `README.md` – Project documentation.

## 9. References

NCBI BLAST: https://blast.ncbi.nlm.nih.gov/Blast.cgi

NCBI Nucleotide Database: https://www.ncbi.nlm.nih.gov/nuccore/
