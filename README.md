# Troubleshooting Pimoroni Inky Impression 7.3 on DietPi (ARMv6)

A troubleshooting runbook documenting the successful setup of a Pimoroni Inky Impression 7.3-inch Spectra 6 display on an original Raspberry Pi Zero W running 32-bit DietPi. The installation initially failed because NumPy and Pillow could not load native shared libraries. After resolving those dependencies, enabling I2C restored automatic display identification. The existing Python virtual environment was preserved throughout.

<img width="400" alt="Pimoroni Inky Display Front" src="https://github.com/user-attachments/assets/bbf67bba-ef06-4424-bc09-03ce3c65529a" />

<img width="400" alt="Pimoroni Inky Display Back" src="https://github.com/user-attachments/assets/847b5fec-5ce0-43ae-a34d-0da8d4b6e600" />


## Environment

| Component | Configuration |
| --- | --- |
| SBC | Raspberry Pi Zero W Rev 1.1 |
| CPU architecture | ARMv6 (`armv6l`) |
| Package architecture | `armhf` (Raspbian) |
| OS | DietPi, Raspbian GNU/Linux 13 (trixie), 13.6 |
| Python | 3.13.5 |
| NumPy | 2.5.5 |
| Inky | 2.7.1 |
| Virtual environment | `~/.virtualenvs/pimoroni` |
| Display | Inky Impression 7.3, E Ink Spectra 6, 800 x 480 (E673) |
| Hostname | `inky73` |
| Date resolved | December 2, 2026 |

Versions above are those reported by the working installation, not minimum supported versions.

## 1. Initial failure: NumPy cannot import

The failure occurred when running the supplied Spectra 6 example:

```bash
source ~/.virtualenvs/pimoroni/bin/activate
cd ~/Pimoroni/inky/examples/spectra6
python stripes.py
```

Relevant traceback:

```text
ImportError: libopenblas.so.0: cannot open shared object file: No such file or directory
ImportError: Importing the numpy C-extensions failed.
```

The application imports `inky.auto`, which loads the Inky package and NumPy. NumPy's compiled extension requires OpenBLAS at runtime. The virtual environment contained NumPy, but the required operating-system library was absent.

### Resolution

```bash
sudo apt update
sudo apt install -y libopenblas0-pthread libgfortran5
sudo ldconfig
```

Verify the runtime libraries and NumPy's linkage:

```bash
ldconfig -p | grep -E 'openblas|gfortran'
find "$VIRTUAL_ENV" -name '_multiarray_umath*.so' -exec ldd {} \;
```

Observed output (abbreviated):

```text
libopenblas.so.0 => /usr/lib/arm-linux-gnueabihf/openblas-pthread/libopenblas.so.0
libgfortran.so.5 => /lib/arm-linux-gnueabihf/libgfortran.so.5
```

Test the import and a numerical operation:

```bash
python -c "import numpy as np; print(np.__version__); print(np.dot([1,2,3],[4,5,6]))"
```

Expected numerical result: `32`.

## 2. Second failure: Pillow native dependencies

Once NumPy loaded, the Inky import progressed to Pillow and failed with:

```text
ImportError: libtiff.so.6: cannot open shared object file: No such file or directory
```

Instead of repeatedly attempting imports and installing one library at a time, inspect all Pillow shared objects:

```bash
find "$VIRTUAL_ENV/lib/python3.13/site-packages/PIL" \
    -name '*.so' -exec ldd {} \; | grep 'not found' | sort -u
```

The following runtime package set was used as the remediation procedure for Pillow on this Trixie environment. Some packages may already be installed or unnecessary for other Pillow builds; use the linkage check to determine what is actually missing.

```bash
sudo apt install -y \
    libtiff6 libjpeg62-turbo libopenjp2-7 \
    libwebp7 libwebpdemux2 libwebpmux3 \
    libfreetype6 liblcms2-2 libraqm0 libimagequant0 libxcb1
sudo ldconfig
```

The subsequent dependency check identified one remaining library:

```text
libavif.so.16 => not found
```

Install the AVIF runtime package:

```bash
sudo apt install -y libavif16
sudo ldconfig
```

### Verify all Python imports

```bash
python -c "import numpy; print('NumPy OK')"
python -c "from PIL import Image; print('Pillow OK')"
python -c "from inky.auto import auto; print('Inky OK')"
```

Observed result:

```text
NumPy OK
Pillow OK
Inky OK
```

This established that the installed Python packages could load on the ARMv6 system. No Python downgrade, source compilation or virtual environment rebuild was required.

## 3. Third failure: display autodetection

With the imports working, the example failed at the hardware identification stage:

```text
Failed to detect an Inky board. Trying --type/--colour arguments instead...
stripes.py: error: the following arguments are required: --type/-t
```

The earlier hardware inventory had shown SPI and GPIO devices but no I2C device:

```text
ls: cannot access '/dev/i2c*': No such file or directory
/dev/gpiochip0
/dev/gpiochip4 -> gpiochip0
/dev/spidev0.0
```

The display uses I2C to identify its EEPROM, SPI for display data, and GPIO for control signals. Missing I2C prevented the automatic identification process.

### Isolation test: specify the display explicitly

```bash
cd ~/Pimoroni/inky/examples/spectra6
python stripes.py --type spectra73
```

Use `spectra73` for this Spectra 6 model, rather than `impressions73`, which identifies a different display variant. Explicit selection is a useful diagnostic fallback for this example script; it is not a repair for an unavailable I2C bus.

### Enable I2C and verify permissions

```bash
sudo dietpi-config
```

In the configuration menu, navigate to Advanced Options and enable I2C. Menu labels may vary with DietPi version. Ensure SPI is also enabled.

```bash
sudo apt install -y i2c-tools
id dietpi
```

If the required device groups exist and the user is not already a member, add them:

```bash
sudo usermod -aG i2c,spi,gpio dietpi
sudo reboot
```

Reconnect and reactivate the virtual environment:

```bash
source ~/.virtualenvs/pimoroni/bin/activate
ls -l /dev/i2c* /dev/spidev* /dev/gpiochip*
i2cdetect -y 1
```

On this dedicated display host, the I2C scan confirmed a responding device at the expected EEPROM address `0x50`:

```text
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: 50 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

Avoid indiscriminate I2C scans on buses with unknown or sensitive peripherals.

## 4. Final validation

```bash
cd ~/Pimoroni/inky/examples/spectra6
python stripes.py
```

Actual terminal output:

```text
Detected Spectra 6 7.3 800 x 480 (E673) AC
```

The example returned to the shell without an exception, and the display test was reported successful. Explicit display arguments were no longer required.

## Root cause analysis

| Failure | Evidence | Corrective action |
| --- | --- | --- |
| NumPy import | `libopenblas.so.0` missing | Install OpenBLAS and GFortran runtime libraries |
| Pillow import | `libtiff.so.6` missing | Install TIFF and other required image-processing runtimes |
| Pillow linkage | `libavif.so.16 => not found` | Install `libavif16` |
| Display identification | No `/dev/i2c*`; autodetection failed | Enable I2C and verify EEPROM response |

The confirmed causes were missing native runtime libraries and an unavailable I2C interface. DietPi's minimal installation is a plausible explanation for the absent libraries, but the original package installation history and wheel provenance were not established. There was no observed evidence that Python 3.13 or ARMv6 incompatibility caused these failures.

The troubleshooting strategy was to isolate each layer, verify the fix and advance to the next failure rather than replace the entire software stack.

## Future troubleshooting runbook

Run the following commands from the active virtual environment to establish the system baseline:

```bash
source ~/.virtualenvs/pimoroni/bin/activate

printf '\n=== Hardware and OS ===\n'
cat /proc/device-tree/model; echo
uname -m
dpkg --print-architecture
cat /etc/os-release

printf '\n=== Python environment ===\n'
command -v python
python --version
python -m pip show numpy pillow inky
python -m pip check

printf '\n=== Native library dependencies ===\n'
ldconfig -p | grep -E 'openblas|gfortran|tiff|avif'
find "$VIRTUAL_ENV" -name '*.so' -exec ldd {} \; | grep 'not found' | sort -u

printf '\n=== Hardware interfaces and permissions ===\n'
ls -l /dev/i2c* /dev/spidev* /dev/gpiochip*
id
```

`pip check` validates Python package requirements, not native shared libraries. An empty `grep 'not found'` result means no unresolved dependencies were reported by the scanned shared objects; it does not prove that every code path is functional.

Follow the diagnostic sequence:

1. If Python imports fail with a missing `.so`, inspect the extension with `ldd` and install the matching runtime package from the configured Raspbian repositories.
2. If an import produces `Illegal instruction`, investigate CPU instruction-set compatibility and wheel provenance before reinstalling. The original Pi Zero W is ARMv6; ordinary Debian ARMHF binaries may target ARMv7 or newer.
3. If imports pass but autodetection fails, check I2C device availability, permissions and the EEPROM response.
4. If autodetection works but the display does not refresh, investigate SPI, GPIO permissions, physical connections, power and the exact display model.
5. Run the supplied `stripes.py` example as the final end-to-end test before debugging custom application code.

## Preserve the known-good environment

Freezing the virtual environment records Python package versions, but does not capture OS libraries or hardware configuration. Record those separately.

```bash
source ~/.virtualenvs/pimoroni/bin/activate
mkdir -p ~/inky-environment-snapshot
cd ~/inky-environment-snapshot

python -m pip freeze > requirements.txt
python -m pip freeze --all > requirements-all.txt
python --version > python-version.txt 2>&1
python -m pip --version > pip-version.txt
cp /etc/os-release os-release.txt
uname -a > kernel.txt
dpkg --print-architecture > architecture.txt

dpkg-query -W -f='${Package}\t${Version}\n' > system-packages.tsv
apt-mark showmanual > manually-installed-packages.txt

git -C ~/Pimoroni/inky rev-parse HEAD > inky-source-commit.txt
git -C ~/Pimoroni/inky status --short > inky-source-status.txt
```

Also record the enabled I2C/SPI settings and user group memberships. Inspect any configuration files and package URLs for credentials or private paths before publishing snapshots to GitHub.

### Optional: archive installed package wheels

```bash
mkdir -p wheelhouse
python -m pip download --only-binary=:all: \
    -r requirements.txt -d wheelhouse
```

This is best-effort: ARMv6/Python 3.13 wheels may not be available from the currently configured package indexes, and direct/local requirements may need separate handling. Preserve the original trusted package sources. Do not substitute ARMv7 wheels simply because they are labeled `armhf`.

### Restore into a separate environment

After restoring compatible system libraries and hardware configuration on the same architecture and Python version:

```bash
python3.13 -m venv ~/.virtualenvs/pimoroni-recovery
source ~/.virtualenvs/pimoroni-recovery/bin/activate
python -m pip install --only-binary=:all: \
    -r ~/inky-environment-snapshot/requirements.txt
python -m pip check
python -c "import numpy; from PIL import Image; from inky.auto import auto; print('Imports OK')"
```

If a complete compatible wheelhouse was successfully archived, use `--no-index --find-links ~/inky-environment-snapshot/wheelhouse` with the install command instead. If binary packages cannot be retrieved, stop and investigate the original package sources before attempting a source build on the Pi Zero W.

Retain the working environment until the replacement passes the display test. A requirements file is a version snapshot, not a guarantee of reproducibility across package repositories or OS releases. Environment recovery was not performed during this incident; the commands above are a proposed recovery procedure.

## Outcome and engineering takeaways

The original Raspberry Pi Zero W successfully ran the Spectra 6 example using Python 3.13.5 and the existing virtual environment. Native dependency inspection with `ldd`, package-level verification, and hardware interface diagnostics isolated the failures without resorting to a full reinstall.

The practical lesson is to distinguish Python package dependencies, operating-system shared libraries and hardware interfaces. Each requires a different diagnostic tool. Preserving a working environment also requires documenting more than `pip freeze`.

## References

- [Pimoroni Inky driver and examples](https://github.com/pimoroni/inky)
- [NumPy import troubleshooting](https://numpy.org/devdocs/user/troubleshooting-importerror.html)
- [DietPi configuration documentation](https://dietpi.com/docs/dietpi_tools/system_configuration/)
- [Debian Trixie package directory](https://packages.debian.org/trixie/)

These are upstream reference resources; the observed results in this runbook come from the local troubleshooting session. Use Raspbian-compatible repositories for this ARMv6 host.
