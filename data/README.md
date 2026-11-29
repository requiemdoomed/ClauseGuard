# Data

| File | Rows | Source | SHA-256 |
|---|---|---|---|
| `paws_train.parquet` | 49,401 | PAWS-Wiki labeled_final [1], Hugging Face `google-research-datasets/paws`, revision `161ece9501cf0a11f3e48bd356eaa82de46d6a09` | `8dc9ad3e5f30ad9a86b290fe236d528ef23a5751fec9a35d99cbacf68ba277cf` |
| `paws_validation.parquet` | 8,000 | same | `7760d829453764ba342a6f562809a8ed21c2c3eec3fd9ffa544089f145d42f6d` |
| `paws_test.parquet` | 8,000 | same | `ae342ff12bb84b84b95f468abf5db6cb7c7bd578271299fe9c99be75b8132f4d` |
| `SemAntoNeg_v1.0.json` | 3,152 | SemAntoNeg v1.0 [2], GitHub `Helsinki-NLP/SemAntoNeg`, commit `6b059edbfc60dfb0872d863adecbeddd6121e8d3` | `2d1435c1ae5e6c768581660c8d86834c3e394fd74ea685f0349f0def704796f7` |

The notebook checks each file against its SHA-256 before using it. If a file is missing or changed, it downloads a fresh copy from the pinned source.

## Licences

PAWS: Google LLC releases the dataset for free use for any purpose and asks for acknowledgement of Google as the data source. It is provided as is, without warranty. See the Licensing Information section of the Hugging Face dataset card.

SemAntoNeg: CC BY 4.0, by T. Vahtola, M. Creutz and J. Tiedemann (University of Helsinki).

[1] Y. Zhang, J. Baldridge, and L. He, "PAWS: Paraphrase adversaries from word scrambling," in *Proc. NAACL-HLT*, 2019, pp. 1298–1308, doi: 10.18653/v1/N19-1131.

[2] T. Vahtola, M. Creutz, and J. Tiedemann, "It is not easy to detect paraphrases: Analysing semantic similarity with antonyms and negation using the new SemAntoNeg benchmark," in *Proc. BlackboxNLP*, 2022, pp. 249–262, doi: 10.18653/v1/2022.blackboxnlp-1.20.
