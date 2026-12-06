## Does AQuA label-noise removal improve recall in Android malware detection
## Final files (in result folder)
- 'scores.csv': scores for all test rows
- 'split.csv': train/validation/test
- 'errors.csv': error sample

## How the scores.csv is produced
Open notebook 'scores_split_errors.ipynb' maintain 'APK_scores.csv', 'MH100K_scores.csv', 
'LAMDA_scores.csv', 'mhtsplit.csv', 'embersplit.csv' and 'lamda_split.csv'. Run all cells and 
then 'scores.csv', 'split.csv', and 'errors.csv'

## Additional notebooks
'apkFilessplit' and 'aqua_APK.ipynb' (EMBER2024 APK), 'MHT-100.ipynb' (MH-100K),
'LAMDA_2024.ipynb' (LAMDA 2024). These notebooks write the score files that are provided 
in the result folder.
