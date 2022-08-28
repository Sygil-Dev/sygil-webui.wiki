# --optimized

## Some users need to run with `--precision full --no-half` it is reported commonly by 16xx nvidia graphics card users

Edit `scripts\relauncher.py`
`python scripts/webui.py` becomes `python scripts/webui.py --no-half --precision=full`

### Basic hardware survey/discussion to be done to find out which graphics cards people are using, and some data on generation times, vram usage etc with a selection of standardized settings

