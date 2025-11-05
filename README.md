
```markdown
# 🔐 Caesar Cipher Encoder & Decoder (Python)

This project is a **simple Caesar Cipher** implementation in Python — a classic encryption technique that shifts the letters of a message by a fixed number of positions in the alphabet.

It allows users to **encode (encrypt)** or **decode (decrypt)** messages interactively via the command line.

---

## 🧠 What is a Caesar Cipher?

The **Caesar Cipher** is one of the oldest encryption techniques, used by Julius Caesar to protect military communications.  
It works by **shifting each letter** in the plaintext by a specific number of positions in the alphabet.

For example:
```
Plaintext:  hello
Shift: 5
Ciphertext: mjqqt
````

---

## 🚀 Features

- Encrypt (encode) or decrypt (decode) text using Caesar cipher logic  
- Handles **non-alphabetic characters** (spaces, punctuation, numbers) without changing them  
- Supports **custom shift values**  
- Allows repeated usage until user decides to exit  
- Simple **ASCII art logo** display using a separate `art` module  

---

## 🧩 How It Works

1. User chooses whether to **encode** or **decode**
2. Enters a message
3. Enters a shift number
4. The program displays the transformed message
5. Option to repeat or exit the program

---

## 🖥️ Example Usage

```bash
Type 'encode' to encrypt, type 'decode' to decrypt:
encode
Type your message:
hello world
Type the shift number:
5
Here is the encoded result: mjqqt btwqi

Type 'yes' if you want to go again. Otherwise, type 'no':
no
Goodbye
````

---

## 🧱 Code Structure

```
caesar_cipher/
├── art.py              # Contains ASCII art logo
├── main.py             # Main program (this file)
└── README.md           # Project documentation
```

---

## 🧰 Requirements

* Python 3.x
* `art.py` file containing your logo (e.g., ASCII art)

Example `art.py` file:

```python
logo = """           
 ,adPPYba, ,adPPYYba,  ,adPPYba, ,adPPYba, ,adPPYYba, 8b,dPPYba,  
a8"     "" ""     `Y8 a8P_____88 I8[    "" ""     `Y8 88P'   "Y8  
8b         ,adPPPPP88 8PP"""""""  `"Y8ba,  ,adPPPPP88 88          
"8a,   ,aa 88,    ,88 "8b,   ,aa aa    ]8I 88,    ,88 88          
 `"Ybbd8"' `"8bbdP"Y8  `"Ybbd8"' `"YbbdP"' `"8bbdP"Y8 88   
            88             88                                 
           ""             88                                 
                          88                                 
 ,adPPYba, 88 8b,dPPYba,  88,dPPYba,   ,adPPYba, 8b,dPPYba,  
a8"     "" 88 88P'    "8a 88P'    "8a a8P_____88 88P'   "Y8  
8b         88 88       d8 88       88 8PP""""""" 88          
"8a,   ,aa 88 88b,   ,a8" 88       88 "8b,   ,aa 88          
 `"Ybbd8"' 88 88`YbbdP"'  88       88  `"Ybbd8"' 88          
              88                                             
              88           
"""
```

---

## 🧪 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/navabdarveshali/caesar-cipher.git
   ```
2. Navigate to the folder:

   ```bash
   cd caesar-cipher
   ```
3. Run the program:

   ```bash
   python3 main.py
   ```

---

## 🧠 Concepts Used

* Loops and conditionals
* String manipulation
* Lists and indexing
* Functions and parameters
* Basic modular arithmetic (`%`)

---

## 🏁 Future Improvements

* Add GUI using Tkinter or a web interface
* Add input validation for shift values
* Add option to save encoded/decoded messages

---

## 🧑‍💻 Author

**Navab Darveshali**
💼 [GitHub Profile](https://github.com/navabdarveshali/cease-cipher.git)
📧 Feel free to fork, star ⭐, and contribute!

---

## 🪄 License

This project is open-source under the [MIT License](LICENSE).

---

> *“The art of encryption is the art of curiosity.”*

