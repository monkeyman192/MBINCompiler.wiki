```
EXE help
EXE version [(-q | --quiet)] [<File>]
EXE [convert] [<Option>...] [<Path>...]

Modes:
  help          Show this help info.
  version       Show version info.
  convert       Convert files between MBIN and EXML formats.

version [(-q | --quiet)] [<File>]
  If no valid <File> is specified, the version for this exe is displayed.
  If <File> is an MBIN, the version that the MBIN was compiled with will be displayed.

version options:
  -q, --quiet   Display a compact version string only, with no decoration.
                For scripts and tools.

convert mode:
  This mode is the default. The convert keyword is optional.
  Convert one or more files between MBIN and EXML formats.

convert options:
  -q, --quiet             Do not display any console messages.
                          Do not wait for key press.
  -y, --yes-to-all
  -n, --no-to-all
  -w, --overwrite
  -f, --force

```