# photoextractor 0.1.2

* Added `\value` documentation to all exported functions and classes, describing
  the class of the returned object and the meaning of its components.
* Replaced the examples with small, executable examples that construct the
  extractor objects, and run `extract()` and `verify_timestamps()` when ExifTool
  is available.
* Replaced the `\dontrun{}` example of `read_img_stamp_date_in_parallel()` with an
  executable example that stamps a generated image.

# photoextractor 0.1.1

* Added `read_img_stamp_date_in_parallel()` to extract timestamps from images using OCR and stamp them into EXIF metadata.
* New dependencies: `tesseract`, `furrr`, and `future`.
* Updated roxygen documentation.
* Example added

# photoextractor 0.1.0

* Initial CRAN submission (fail).

