## Inherent gotchas due to design
  - Encoding a file of size 0 bytes with --no-meta option enabled will result in a sbx container of size 0 bytes
    - If you try to decode the resulting sbx container using osbx, osbx will report no usable blocks are found and report as failure
    - This is because while it is a valid sbx container, it is impossible to distinguish the sbx container from a generic empty file
    - But due to error handling behaviour specified in specs(that osbx does not delete generated files), you still get an empty file as the decoded output, so osbx still (unintentionally) decodes correctly