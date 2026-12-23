# wiiu_pak_extractor

A simple PAK extractor and decoder.

Tested on **Bayonetta 2 (Wii U)** using `extracted/sound/pck/All.pck` and it worked fine. Other files and games have not been tested, so try it yourself.

## Build

```bash
git clone [https://github.com/cash-to-burn/wiiu_pak_extractor.git](https://github.com/cash-to-burn/wiiu_pak_extractor.git)
cd wiiu_pak_extractor
cmake -S . -B build
cmake --build build/
```

## Usage

```bash
./main -pak file.pak -output output_file -decode
```

- `-pak file.pak` — Input PAK file
- `-output output_file` — Output file
- `-decode` — Optional flag to decode the extracted `.wem` files
