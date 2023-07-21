## Breaking Changes

### Date Formatting Mask `D` and `DD` Changed (2021)

All use of `DateFormat` that use masks such as `YYYY-MM-DD` must change the `DD` mask. Prior to 2021, this meant "day of the month, with leading zeroes." In 2021+, this now means "day of the year." Masks must be updated to `YYYY-MM-dd` or to accurately match the documentation: `yyyy-mm-dd`.

[Adobe's information about this change](https://helpx.adobe.com/coldfusion/kb/dateformat-function-coldfusion-2021.html)