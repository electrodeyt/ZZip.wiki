The ZZip File Format uses a very simple method of storing Information: First come the so called "Magic Bytes". These identify both that the file is a ZZip file and the version of the ZZip file. The Magic Bytes change with every version, and are ASCII Characters. In Version 1, the Magic Bytes are "ZZIP1.0".
The Magic Bytes are then followed by three spaces, in order to provide a safe way of identifying the beginning of the compressed data. The compressed data is and should be made with Python 3. In order to make a piece of Software capable of Extracting or Making ZZip files, you will need the following Filters:
    
    filterstouse = [
    {"id": lzma.FILTER_DELTA},
    {"id": lzma.FILTER_LZMA2, "preset": 9 | lzma.PRESET_EXTREME},
    ]

The file format in Python is *FORMAT_RAW*. The rest should be easy enough not to require more information.