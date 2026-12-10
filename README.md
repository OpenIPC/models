# models

Neural network model files and auxiliary data for OpenIPC projects.
The repository holds descriptions only; the files live in releases.

## nvr: OCR3 plate OCR engine

The [plate-ocr3](../../releases/tag/plate-ocr3) release holds the files of
the second OCR engine of nvr (`PLATE_OCR_ENGINE=ocr3`, see
[docs/TROUBLESHOOTING.md](https://github.com/OpenIPC/nvr/blob/main/docs/TROUBLESHOOTING.md)
in the nvr repo):

* `saved_model.xml` + `saved_model.bin` — OpenVINO inference (8.3 MB);
* `patterns_data.json` — country plate pattern table.

Base URL for `PLATE_OCR3_MODEL_URL`:
`https://github.com/OpenIPC/models/releases/download/plate-ocr3`
