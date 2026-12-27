# Dataset inventory

The 14 supplied data files are preserved byte-for-byte. Four additional files used by Chapter 13 were recovered from the original course archive and the book’s recorded experiments. The two result CSVs are frozen outputs, not newly trained models; they allow Chapter 13 to run without executing Chapters 11 or 12 first.

NVIDIA.csv, paris_temperature.csv and hanoi_daily.xlsx are byte-identical to the original inputs of the manuscript. Derived Excel and preprocessed NVIDIA files are included as supplied; the notebooks reconstruct their own features from raw data and do not silently substitute processed files. Keep this directory private unless you have permission to redistribute the third-party data.

| File | Status | Source | SHA-256 | Bytes |
|---|---|---|---|---:|
| data_daily_after_basic_understand.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/data_daily_after_basic_understand.xlsx | 3b99df7856a08a5f631a1a60a01c3d061824e1334dc45fb2d651f4e72b9cc70a | 596113 |
| hanoi_daily.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/hanoi_daily.xlsx | 76b67c31236d2fb246b80de63d5ae13e557018a93f31db69dbcf993a95ca5a2b | 652501 |
| NVIDIA.csv | Supplied | data_time_series_book.zip / data_time_series_book/NVIDIA.csv | add8c4f04aa0e54c43fd7b4b458207c75e694930ebfbd81ead7fdb1029d28b93 | 90521 |
| NVIDIA_preprocessed.csv | Supplied | data_time_series_book.zip / data_time_series_book/NVIDIA_preprocessed.csv | 13405b052384122a9d0e495352048bcf8d0047c753228c2a23ea2486ff3c9fc0 | 75556 |
| paris_temperature.csv | Supplied | data_time_series_book.zip / data_time_series_book/paris_temperature.csv | 71161e1a2dc82a1737322d1cb48bcb125fee0e524e4d84787f4faa1106abe873 | 126188 |
| test_data.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/test_data.xlsx | a68bdf682697c13b927f562c059f5a8c87836741cdd0c192c0f1ac4b389f1c19 | 175787 |
| train_data.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/train_data.xlsx | 7fff05afec454adb0b01a216193b3786ecaef694b1e0e0281314dd5229139475 | 775567 |
| val_data.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/val_data.xlsx | 4cc9138ae5905218fc27637368868fa731103ca91ae219a29823fa2fd58e80bc | 127064 |
| X_test.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/X_test.xlsx | 9d459df3a7b7fff6b484a791e5bb6a0e9c82d3c6d3b7795fcd8f2d9e9acda824 | 170217 |
| X_train.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/X_train.xlsx | 62e3709859000451bd58cec9d33bc9ba359203f9290f8f2f09c3643df29638b2 | 750220 |
| X_val.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/X_val.xlsx | 11e1e499a0f91341a3ca18e02d7eac9fb9130e1e335c21183110957448bdef8f | 123045 |
| y_test.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/y_test.xlsx | be98e1e793174da393f7bf3ab1af0f7a0a9884e932fef2706ec7718dfc63886f | 9677 |
| y_train.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/y_train.xlsx | c2ec0b0b59fabbbe4086ca0ca713ee3d55d4abf13a36ac3f8b76bb332c88c387 | 25413 |
| y_val.xlsx | Supplied | data_time_series_book.zip / data_time_series_book/y_val.xlsx | 0255af95c7111ac9847a8f4f8060d0613b11c5a9c56c219635d208f0a49b93ab | 8286 |
| HPG.csv | Added — original input | time_series_book_folder.zip / time_series_book_folder/data/HPG.csv | 53c90cbb35a819aa6e6b08c325c368af118c31e6ec95fba6315469a24dd75429 | 77152 |
| SP500.csv | Added — original input | time_series_book_folder.zip / time_series_book_folder/data/SP500.csv | deaed103f512a455f64fb4883f525737a2228b899d9367f7c9ee07ab06a4cceb | 81728 |
| nvidia_predictions.csv | Added — archived model output | results/ch12/nvidia_predictions.csv | 2018bbd6b47f21fcb21f887036c5ca077a3e60307fec149063b21d5d49d9aca9 | 1866 |
| paris_one_day_scores.csv | Added — archived model output | results/ch11_models/paris_one_day_scores.csv | 7aaef48949bc5de6e575faf55af9a4ec5114dcccbbbeca065ced11ea4823cc66 | 1066 |
