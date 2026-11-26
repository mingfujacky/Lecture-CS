---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
---
# Digital Data Representation
- Bit and byte
- Different base representation
- Storing integer
- Storing floating-point
- Storing text
- Storing image
- Storing sound

# Bit
- Bit (binary digit) is the most basic unit of information in computing and communication. 
- Bit represents a logical state with one of two possible values like 0 or 1, true/false, yes/no, or on/off
- Binary system is simple, logical and unambiguous.
- Binary operations are easy to implement with digital electronic circuitry.

# Binary Operations and Logical Gates
Logical gate is an electronic circuit that performs logical operations on 0s and 1s.
![w:500 logical operation and gate](asset/image/ch01_logical_operation_gate.png)

# Logic Gate Help Make Arithmetic Circuit - Half Adder
- Half adder is used to add two 1-bit inputs to generate sum and carry as outputs.
  - Sum = A ⊕ B where A,B are the Inputs (XOR)
  - Carry = A.B where A,B are the Inputs (AND)
![w:500 half-adder](asset/image/ch02_half_adder.png)

# Logic Gate Help Make Memory Circuit - Flip-Flop
- Flip-flop is a circuit to store binary data; keep the state of output until the next excitement.
- SR (Set-Reset) Flip-Flop
  - Has two input lines: set (x) and reset (y) and one output line (z).
  - x = 1, y = 0: set z to 1
  - x = 0, y = 1: reset z to 0
  - x = 0, y = 0: holds current state

# A Simple SR Flip-Flop Circuit
![w:1200 sr-flip-flop](asset/image/ch02_flip_flop.png)

# Bit Patterns
- The bit pattern is a sequence of bits used by computers to store and represent data, like text, numbers, sound, or image.
- N bits can generate 2<sup>n</sup> different combinations to represent 2<sup>n</sup> bit patterns. 

# Byte (8 bits = 1 byte)
- Byte is a unit of digital information that most commonly consists of eight bits. (8 bits = 1 byte)
- Historically, the byte was the number of bits used to encode a single character of text in a computer and for this reason it is the smallest addressable unit of memory in many computer architectures. 
- 8 bits generate 256 different objects (bit patterns), which is enough to represent English character set, including 26 uppercase and 26 lowercase letters, 10 numbers, 33 punctuations, 33 control characters.
- In ASCII, one character is represented by 8 bits.

# Unit of Size
| Unit| Full Name | Exact Bytes | Approximate Bytes | Example |
| --- | --- | --- | --- | --- |
| KB | Kilobyte | $2^{10}$ | $10^3$ | The size of this file is about 238 KB. |
| MB | Megabyte | $2^{20}$| $10^6$ | The size of this image is about 3.6 MB. |
| GB | Gigabyte | $2^{30}$| $10^9$ | The capacity of this DVD is 4.7 GB. |
| TB | Terabyte | $2^{40}$ | $10^{12}$ | This high-capacity disk can store 20 TB of data. |

# Representing Numeric
![w:1200 numeric](asset/image/ch02_represent_numberic.png)


# Binary / Octal / Decimal / Hexadecimal Representation
- Decimal: 0 ~ 9 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **45<sub>10</sub>**
- Binary (bin): 0, 1  &nbsp;&nbsp;  **101101<sub>2</sub>** or 0b101101
- Octal (oct): 0 ~ 7 &nbsp;&nbsp;  **55<sub>8</sub>** or 0o55
- Hexadecimal (hex): 0 ~ 9, A ~ F &nbsp;&nbsp;  **2d<sub>16</sub>** or 0x2d
*-* A: 10, B: 11, C: 12, D: 13, E: 14, F: 15

- Binary is usually too long for human to remember. Binary to Hex is straightforward. 0010111010110101 → 2EB5

# Binary, Octal, and Hexadecimal Notation and Conversion to Decimal Notation (1/2)
- Decimal notation: 523<sub>10</sub> = 5×100 + 2×10 + 3×1 = 5×10<sup>2</sup> + 2×10<sup>1</sup> + 3x10<sup>0</sup>
- Binary notation: 1000001011<sub>2</sub> = 1×2<sup>9</sup> + 1×2<sup>3</sup> + 1×2<sup>1</sup> + 1×2<sup>0</sup>
- Octal notation: 1013<sub>8</sub> = 1×8<sup>3</sup> + 1×8<sup>1</sup> + 3×8<sup>0</sup>
- Hexadecimal notation: 20B<sub>16</sub> = 2×16<sup>2</sup> + 11×16<sup>0</sup>


# Binary, Octal, and Hexadecimal Notation and Conversion to Decimal Notation (2/2)
- Decimal notation: 0.123<sub>10</sub> = 1×10<sup>-1</sup> + 2×10<sup>-2</sup> + 3×10<sup>-3</sup>
- Binary notation: 0.101<sub>2</sub> = 1×2<sup>-1</sup> + 0×2<sup>-2</sup> + 1×2<sup>-3</sup>



- The number represented by d<sub>n</sub>d<sub>n-1</sub>...d<sub>2</sub>d<sub>1</sub>.r<sub>1</sub>r<sub>2</sub>...r<sub>m-1</sub>r<sub>m</sub> with base B is:
d<sub>n</sub>×B<sup>n-1</sup> + d<sub>n-1</sub>×B<sup>n-2</sup> + ... + d<sub>2</sub>×B<sup>1</sup> + d<sub>1</sub>×B<sup>0</sup> + r<sub>1</sub>×B<sup>-1</sup>+ r<sub>2</sub>×B<sup>-2</sup> + ... + r<sub>m-1</sub>×B<sup>-(m-1)</sup> + r<sub>m</sub>×B<sup>-m</sup>

- <span class="blue-text">[Lab] Convert 10110101.1101<sub>2</sub> to decimal </span>




# Converting Decimal Notation to Binary / Octal / Hexadecimal Notation
![bg right:50% w:600](
https://docs.f5ezcode.in/~gitbook/image?url=https%3A%2F%2F3362868160-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-L_r09305cCOiVsKX4GC%252F-LdbAaNUSjLJ4JCj636w%252F-LdbBjSEjvD4kSdxDMv5%252F2.1.4.png%3Falt%3Dmedia%26token%3D47bd4afd-37cf-42f9-b0b8-da0c9f4ab929&width=768&dpr=2&quality=100&sign=56845e24&sv=1)

<span class="blue-text">[Lab] Convert 181<sub>10</sub> to binary </span>
<span class="blue-text">[Lab] Convert 0.8125<sub>10</sub> to binary </span>

# Binary Repeating Decimals
- Although a finite-bit binary representation can never precisely represent the decimal 0.1, in general cases, you may simply have to tolerate this small error.
- If you are truly concerned about the precision of floating-point numbers—for example, in calculations for nuclear reactors or spacecraft landing trajectories—you can use the Python decimal module to control floating-point precision
![bg left:40% w:300](asset/image/ch01_二進位的循環小數.png)

# Conversion between Binary and Hexadecimal
<div class="grid">
    <img src="asset/image/ch01_二進位轉十六進位.png" alt="Linking relational tables">
    <img src="asset/image/ch01_十六進位轉二進位.png" alt="A relational diagram">
</div>

# Storing Integer
- Two's complement notation (二補數表示法) is the most common method of representing signed (positive, negative, and zero) integers on computers.
- Two's complement uses the most significant bit as the sign to indicate positive (0) or negative (1) numbers
  - The nonnegative numbers are given their unsigned representation (6 is 0110, zero is 0000)
  - The negative numbers are represented by the rightmost zeros and the first 1 on the far right remain unchanged, and the rest of the digits are converted to complements (−6 is 1010).

# Coding -6 in Two’s Complement Using 4 Bits
![w:800 -6 in two's complement](asset/image/ch01_負6的二補數法.png)

# Steps to Get Two's Complement of 40 Using 8 Bits
- Convert 40 to a binary value of 101000
- Fill in 0 to the left of the binary value, so that 00101000 has a total of 8 bits
- Because the number to be represented is positive, so 00101000 is the request.

# Steps to Get Two's Complement of -40 Using 8 Bits
- Convert 40 to a binary value of 101000
- Add 0 to the left of the binary value so that 00101000 has a total of 8 bits
- Since the number to be represented is negative, the three zeros on the far right and the first 1 remain unchanged, and the rest will turn the original 0 to 1; The original 1 to 0 gets 11011000

# What is The Value of The Two's Complement "11011000"
- Because the leftmost bit is 1, keep the three zeros on the far right and the first 1 on the far right first, and then turn the other bits from 0 to 1; The original 1 to 0 gets 00101000
- Convert the binary 00101000 to the decimal 40 and add a negative sign to get -40

# The Two's Complement Notation
![w:800 two's complement list](asset/image/ch01_二補數法列表.png)

# Add Two Integer in Two's Complement Notation
- Align the two digits from the rightmost digit first, and if the digits in relative positions add up to two or more, there will be a carry.
- If there is a carry, it is passed to the left; If the leftmost digits add up to have a carry, the carry is ignored.
- Overflow
  - After adding two positive numbers, if the leftmost sign is 1, there is an overflow.
  - After adding two negative numbers, if the leftmost sign is 0, there is overflow.

# Add Two Positive Numbers in Two's Complement Notation
![w:800 add two positive numbers](asset/image/ch01_兩個正數相加.png)
  
# Add One Positive and One Negative Numbers in Two's Complement Notation and the Result is Positive
![w:800](asset/image/ch01_一正一負相加結果為正.png)

# Add One Positive and One Negative Numbers in Two's Complement Notation and the Result is Negative
![w:800](asset/image/ch01_一正一負相加結果為負.png)

# Add Two Negative Numbers in Two's Complement Notation
![w:800](asset/image/ch01_兩負相加.png)
  
# (Positive) Overflow 
- The result of the addition of the sign bits is 1, that is, the addition of two positive numbers is negative. 
- Because the maximum positive number of 8-bit in two's complement notation is 127, and the result here is 129, which is beyond the positive storage range
![w:800](asset/image/ch01_positive_overflow.png)

# (Negative) Overflow
- The result of the addition of the sign bits is 0, that is, the addition of two negative numbers is inversely positive.
- Because the minimum negative number of 8-bit complements is -128, and the result in this case is -129, which is already less than the negative storage range.
![w:800](asset/image/ch01_negative_overflow.png)

# Example of Addition
![w:800](asset/image/ch01_example_of_addition.png)

# Subtraction in Two's Complement Notation
- For example, the subtraction problem 7- 5 is the same as the addition prob-
lem 7 + (-5). Consequently, if a machine were asked to subtract 5 (0101) from 7 (0111), it would first change the 5 to -5 (1011) and then perform the addition process of 0111 + 1011 to obtain 0010, which represents 2
![w:800](asset/image/ch01_substraction.png)

# Storing Floating-Point Number
- Floating-point notation is the most common way computers represent real numbers
- 536.87 is scientifically marked as 5.3687×10<sup>2</sup>, and floating-point notation works on the same principle by moving the decimal point to "float" to the standard position.
- Normalization action to scientific notation: 10110.100011 --> 1.0110100011 * 2<sup>4</sup>
  - The value to the left of the decimal point must be 1.
  - The 0110100011 to the right of the decimal point is called the mantissa(尾數) and the exponent(指數) is 4
- At present, the floating-point notation is mainly based on the IEEE 754 standard, and there are three main parts: sign bit + exponent + mantissa
 
# Precision of Floating-Point Number
- Single-precision: 1 bit for sign bit, 8 digits for exponent; 23 digits for mantissa
- Double-precision: 1 bit for sign bit; 11 digits for exponent; 52 digits mantissa
- Sign bit: 1 digit, 0 for positive numbers; 1 for a negative number.
- Exponent: 8 / 11 digits, expressed as excess 127 (Excess 127: the value obtained by subtracting 127 from the digit value is the real stored value)
- Mantissa: 23 / 52 digits, starting from the standardized decimal point, and the insufficient digits are filled with 0.

# Use IEEE 754 to Convert 10110.100011 to Single-Precision Floating-Point Number
- Normalize to 1.0110100011×2<sup>4</sup>
- Positive number, so the sign bit is 0
- Mantissa: 0110100011
- Exponent: 4, stored in excess of 127, 127 must be added, obtain 131. Then, convert 131 to get 10000011
- Therefore, 10110.100011 is stored according to the IEEE 754 standard **0**10000011**01101000110000000000000**。
 
# Convert -0.0010011
- Normalize to -1.0011×2<sup>-3</sup>
- Negative number, so the sign bit is 1
- Mantissa: 0011
- Exponent: -3, stored in excess of 127, 127 must be added, obtain 124. Then, convert 124 to get 01111100
- Therefore, -0.0010011 is stored according to IEEE 754 standard 10111110000110000000000000000000

# What Single-Precision Floating Point Number is Represented as 01000010100101000110000000000000?
- Sign bit is 0, so it is a positive number
- Exponent: 10000101 = 133, subtract 127 to get 6
- Mantissa: 0010100011
- Therefore: +1.0010100011 * 2<sup>6</sup>, that is, 1001010.0011。

# What Single-Precision Floating Point Number is Represented as 10000010100101000110000000000000?
- Sign bit is 1, so it is a negative number
- Exponent: 00000101 = 5, subtract 127 to get -122
- Mantissa: 0010100011
- Therefore: -1.0010100011 * 2<sup>-122</sup>

# Storing Text
- **ASCII**: In 1963, the American Standards Association (ASA) published ASCII (American Standard Code for Information Interchange) is the most popular public standard today.
- **Unicode**: Unicode is a universal character encoding standard maintained by the Unicode Consortium. Its first version was published in 1991. Unicode is closely coordinated with the international standard ISO/IEC 10646 and defines three encoding forms:
  - UTF-8 is the most commonly used character encoding on the internet.
  - UTF-16 is used to represent strings in Java and by many Windows APIs.
  - UTF-32 is used internally by some UNIX/Linux systems (such as for wide-character string processing).

# ASCII Encoding
ASCII: American Standard Code for Information Interchange
Each character occupies one byte, using 7 bits, with the most significant bit being 0, defining 128 characters
- English letters (upper & lower)
- 0 ~ 9
- Punctuation marks, parentheses and other symbols
- Control characters, such as backspace, line feed,...
![bg right:50% w:500 ASCII](https://www.runoob.com/wp-content/uploads/2022/03/ascii-1-1.png)

# Unicode Encoding
Unicode uses two bytes to represent a character, regardless of the platform or programming language.
Character | Unicode   
------|:----
H|00000000 01001000
i|00000000 01101001
!|00000000 00100001
你|01001111 01100000
好|01011001 01111101

# Unicode Coverage
[search unicode of a character](https://codepoints.net)
![w:800](asset/image/ch01_unicode_list.png)

# Unicode Implementation: UTF-8, UTF-16, UTF-32
- Unicode system has two parts: encoding and implementation
- To save space in data transmission and storing, the implementation methods of Unicode encoding may vary in terms of system platforms, which we call **Unicode Transformation Format (UTF)**
![bg right:50% w:600](asset/image/ch01_UTF8_16_32.webp)

# UTF-8
- UTF-8 is a way to translate Unicode's code points into bytes for storage/transmission.
- For the purpose of saving space, UTF-8 optimizes Unicode encoding, using one to four bytes to re-encode all Unicode characters, thereby increasing storage and transmission efficiency ASCII (English): 1 byte, Latin extended: 2 bytes, Chinese / Japan / Korea: 3 bytes, Emoji / Rare used characters: 4 bytes

<style scoped>
table {
  font-size: 20px;
}
</style>

Character |UTF-8   
------|:----
H|01001000
i|01101001
!|00100001
你|11100100 10111101 10100000
好|11100101 10100101 10111101

# Storing Image - Bit map techniques
- An image is represented as a grid of pixels. 
- Pixel is short for “picture element.”
- Color models: RGB, HSV, etc.
- Display: bitmap images can be displayed on LCD screens.
- Capture: scanners and digital cameras produce bitmap images.

# Storing Image - Vector techniques
- Represent images using geometric shapes, such as lines and curves.
- Can be scaled without losing image quality.
- Examples: SVG (Scalable Vector Graphics), TrueType font (TTF).
- Applications: CAD, graphic design, and printing.

# Storing a Black-and-White Photo  
- Taking a black-and-white photo as an example, a small part of the photo records the gray scale (0~255) of each square, and each square can be represented by eight digits (eight zeros and 1s can have 256 combinations).
- https://market.cloud.edu.tw/resources/video/1836100
- Reference: [![Image bit map](https://i.ytimg.com/vi/mAMTXJJQBDI/default.jpg)](https://youtu.be/mAMTXJJQBDI?si=8OFtSegqQM9_s0S9)

# Storing Sound - Sampling
![w:400](asset/image/ch01_聲音編碼.png)
[![Image bit map](https://i.ytimg.com/vi/_NJaoQUJtmo/mqdefault.jpg)](https://youtu.be/_NJaoQUJtmo?si=pPx1HRcV0QRbIIFF)

# Storing Sound - MIDI
- MIDI (Musical Instrument Digital Interface) does not contain sound. It contains instructions for playing music.
- For example, MIDI can tell a computer:
  - 🎹 Which note to play — C4
  - ⏱️ When to start and stop
  - 💪 How hard the key is pressed — Velocity
  - 🎼 Which instrument to use — Piano, guitar, etc.
  So, the same MIDI data can be played as a piano, violin, guitar, or other instrument.

MIDI = Digital music score + playing instructions
MP3/WAV = Recorded sound

# Q1: A digital system needs to represent 500 distinct states. What is the minimum number of bits required?

- (A) 8 bits
- (B) 9 bits
- (C) 10 bits
- (D) 11 bits

# Q2: What is the decimal equivalent of the binary number 10110.101?

- (A) 22.625
- (B) 22.500
- (C) 22.750
- (D) 23.625

# Q3:Which of the following is the 8-bit two's complement representation of the decimal number -45?

- (A) 10101101
- (B) 11010010
- (C) 11010011
- (D) 00101101

# Q4: A company wants to store a logo that can be enlarged without losing image quality. Which representation is most suitable?

- (A) An 8-bit grayscale bitmap
- (B) An SVG vector image
- (C) A 24-bit RGB bitmap
- (D) A high-resolution bitmap

# Q5: IEEE 754 Floating-Point Representation
The binary number 101.101 is stored using IEEE 754 single-precision floating-point notation. What is its stored 8-bit exponent? Hint: The exponent is excessed by 127.

- (A) 10000001
- (B) 10000010
- (C) 01111111
- (D) 00000010