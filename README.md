# Photo Location Map test resources

Files for testing [Photo Location Map](https://github.com/TomoyukiAota/photo-location-map) that are too large to keep
in its repository. Each is listed below with its source and license, which apply to that file, not to this repository
as a whole.

This repository is private: `cr3/IMG_0028.CR3` holds the serial numbers of the camera that took it, which are kept out
of public places.

## cr3/IMG_0028.CR3

A photo of a Canon EOS Rebel T8i (EOS 850D), as the camera wrote it, 22.6 MB: the sensor data, the three JPEGs that
the camera wrote in the file (160x120, 1620x1080 and 6000x4000), a location and a shooting time.

| | |
| --- | --- |
| Author | Len Philpot |
| Source | `IMG_0028.CR3` of the first post of [Sunrise over a cypress lake](https://discuss.pixls.us/t/sunrise-over-a-cypress-lake/40151), a Play Raw of discuss.pixls.us, posted on 2023-10-28 |
| License | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), as the author licensed the file in that post |
| Changes | None |
| SHA-256 | `95d64f6f0fdf3425710b2676fcf4e501d6cc15684c5874e546e357fb380d4877` |

Its EXIF data say "Copyright Len Philpot, All Rights Reserved", and the author licensed the file under CC BY-SA 4.0
in the post above.

Photo Location Map's test file `test/e2e/fixtures/IMG_0028-without-sensor-data.CR3` is this photo without its sensor
data, and with the serial numbers replaced with zeros. That repository's `script/test-fixtures/make-cr3-fixture.js`
makes it again from this file:

```sh
node script/test-fixtures/make-cr3-fixture.js <path of IMG_0028.CR3>
```
