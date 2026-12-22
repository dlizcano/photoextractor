## Resubmission

This is a resubmission. In this version I have:

* Added `\value` sections to all `.Rd` files (including `FolderExtractor.Rd` and
  `VideoFrameExtractor.Rd`), documenting the class (S7 objects, data frame,
  character vector) and the meaning of the returned values, and stating the
  side effects where relevant.
* Added small executable examples to every `.Rd` file. The examples build the
  extractor objects and, when ExifTool is available, run `extract()` and
  `verify_timestamps()`. The `read_img_stamp_date_in_parallel()` example
  generates a small image with a printed timestamp and stamps it, so it runs
  during checks instead of being wrapped in `\dontrun{}`.
* Added `GEMINI.md` to `.Rbuildignore` to remove the non-standard top-level
  file from the source tarball.

## R CMD check results

0 errors | 0 warnings | 0 notes

* This is a new submission.
