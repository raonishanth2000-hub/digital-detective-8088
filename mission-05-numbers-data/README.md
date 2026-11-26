# Mission 5 — Numbers and data

## 1. Task / objective
Convert numbers between decimal, binary and hexadecimal, check them using python, make a small converter and learn how text is stored.

## 2. Work completed
### Task 5.1

|Question| Your working and answer|
|--|--|
|Convert decimal 13 to binary|1101|
|Convert decimal 25 to binary|11001|
|Convert binary 1010 to decimal|10|
|Convert hexadecimal A to decimal|10|
|Convert hexadecimal 1F to decimal|31|
|Convert binary 1111 to hexadecimal|F|

### Task 5.2

- decimal to binary: bin(13) -> '0b1101'
- decimal to binary: hex(10) -> '0b11001'
- binary to decimal: int(0b1010) -> 10
- hexadecimal to decimal: int(0xA) -> 10
- hexadecimal to decimal: int(0x1F) -> 31
- binary to hexadecimal: hex(0b1111) -> '0xF'

### Task 5.3

|Test number|Binary output|Hexadecimal output|
|--|--|--|
|25|11001|19|
|67|1000011|43|
|10|1010|A|

### Task 5.4

- ASCII value of 'A' is 65 and 'a' is '97'
- Encoding is required to save storage, prevent garbage texts and for global language support
- emoji's such as '😂' is not encoded in ASCII

## 3. Commands / tools used
- `hex()` - converts to hexadecimal
- `bin()` - converts to binary
- `int()` - converts to decimal
- `input()` - to take the number from the user
- `python3 number_converter.py` - to run the converter

## 4. My understanding
Use of hex(), bin() to convert to different base.

## 5. Difficulties faced
- Knowing the in-built functions in python to convert from one base to other

## 6. How I resolved them
Used google to search about this in-built function

## 7. Evidence / files
- `README.md`
- `number_converter.py`

## 8. Commit details
Commit message - "Build number converter and practise data representation"

Committed and pushed to GitHub on the master branch.
