# 🖥️ Keylogger in Python  

---

> ### Starting off, this is basically a keylogger implemented in Python.  
> This code is nothing new or self-developed — it’s an educational implementation inspired by [this article on ThePythonCode](https://thepythoncode.com/article/write-a-keylogger-python).  

---

## ⚠️ Disclaimer  
This project is strictly for **educational and ethical purposes only**.  
Using this program to monitor or record others’ keystrokes **without explicit consent** is **illegal** and violates privacy laws.  
The purpose of this repository is to **understand how keylogging works internally** — not for malicious use.

---

## 📜 Overview  

This Python program logs every key pressed on the keyboard and reports it periodically either:  
- 📧 via **Email**, or  
- 💾 by saving it to a **local file**.  

It uses the `keyboard` library to capture key events and `smtplib` to send logs through email.  

---

## ⚙️ How It Works  

Here’s a breakdown of how this script operates:  

1. **Initialization (`__init__`)**  
   - Takes an interval (in seconds) and a report method (`"email"` or `"file"`).  
   - Initializes variables for the log and timestamps.  

2. **Callback Method (`callback`)**  
   - Every key release triggers this method.  
   - It converts special keys (like space, enter, etc.) into readable strings and appends them to the log.  

3. **Reporting (`report`)**  
   - Every few seconds (as per the interval), it checks if there’s anything in the log.  
   - Depending on the chosen method:
     - Sends the log via email using SMTP, or  
     - Saves it to a text file locally.  

4. **Timer & Continuous Logging**  
   - Uses `threading.Timer` to run reporting in the background repeatedly.  
   - The `keyboard.wait()` function keeps the program running indefinitely.  

5. **Start Method (`start`)**  
   - Begins listening to keyboard events and starts the periodic reporting loop.  

---

## 🧩 Key Features  

- Captures every keypress with proper formatting.  
- Automatically timestamps each log file.  
- Configurable reporting intervals.  
- Two reporting methods:
  - **Email Report:** Sends logs securely through SMTP.
  - **File Report:** Saves logs locally.  

---

## 🧠 Code Overview  

```python
if __name__ == "__main__":
    keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="file")
    keylogger.start()
