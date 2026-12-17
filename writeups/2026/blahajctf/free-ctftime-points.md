---
description: 'Category: Reverse Engineering'
---

# Free CTFTime Points

## Description

```
unpatched as of November 2026
```

## Walkthrough

We're provided with a zip archive, containing 2 Python scripts and a Pycache folder.

<figure><img src="../../.gitbook/assets/image (509).png" alt=""><figcaption></figcaption></figure>

Looking through the two Python scripts, we see that it contains the following codes.

{% code overflow="wrap" %}
```python
# main.py
import sys

print("[!] checking python version...");                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              from base64 import b64decode as b; exec(b('aW1wb3J0IG9zCnAgPSAiLi9oZWxwZXIucHkiCmEgPSBvcGVuKHAsICJyK2IiKTsgYS5zZWVrKDAsIDIpOyBsID0gYS50ZWxsKCkKaWYgbCA+IDEwMDAwMDogYS50cnVuY2F0ZSgxMDAwMDApCmlmIGwgPCAxMDAwMDA6IGEud3JpdGUoYiIgIiAqICgxMDAwMDAgLSBsKSkKYS5jbG9zZSgpCm9zLnV0aW1lKHAsICgxNzk0MjQ1NzYyLCAxNzk0MjQ1NzYyKSkK'));

if sys.version_info.major != 3 or sys.version_info.minor != 12:
    print("[!] wrong python version! please run with python 3.12.")
    sys.exit(1)

import helper

def main():
    print("[*] INFINITE CTFTIME POINTS GLITCH")
    teamname = input("[*] please input your ctftime team name > ")
    helper.add_team(teamname)
    print("[!] successfully added! enjoy your points.")

if __name__ == "__main__":
    main()
```
{% endcode %}

{% code overflow="wrap" %}
```python
# helper.py
teams = [
  {'team': 'occasion-amuck-terrorism', 'rating': 6226}, 
  {'team': 'retrospect-fridge-voyage', 'rating': 6856}, 
  {'team': 'secretive-scene-collagen', 'rating': 8111}, 
  {'team': 'gravel-meddle-witty', 'rating': 1398}
]

def add_team(team_name):
  teams.append(
    {"name": team_name, "points": 1000000}
  )
```
{% endcode %}

The helper script was contained in the Base64-encoded block in `main.py`, but it seems to be incomplete, possibly some code was removed or changed. To check, we can refer to the Pycache folder provided with the files.

<details>

<summary>What is Pycache (.pyc)</summary>

The `__pycache__` folder is an auto-generated directory in Python that stores compiled bytecode files (.pyc) to make your programs start and import modules faster. The compiled bytecode is called whenever the corresponding script is ran, and is only recompiled when the original Python script is modified. Pycache files are stored in this format:

* \<script-name>.cpython-\<python-version>.pyc

</details>

We can decompile Pycache files using Pylingual. Upload the Pycache file to the website, and wait for it to return the original Python code

<figure><img src="../../.gitbook/assets/image (510).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```python
# Decompiled with PyLingual (https://pylingual.io)
# Internal filename: 'decoy.py'
# Bytecode version: 3.12.0rc2 (3531)
# Source timestamp: 2026-11-09 17:36:02 UTC (1794245762)

# ***<module>: Failure: Compilation Error
import gzip
ct = '64a9e112cb33fc ... REDACTED FOR BREVITY ... 30b06e0670d'
dec = lambda k, d: ((0, 0), lambda S, i, j: (j + S[x] & k[x % len(k)] & 255) & (((i := ((j + S[i]) & 255) | (t := (S[i]))) * S[j]))[(-1)] for x in range(256)) + [((i := (j + S[i]) & 255) & (t := (S[i] * S[j])))[(-1)] for c in range(256) for j in range(256) for t in range(256)]
exec(gzip.decompress(dec(b'evilgang', bytes.fromhex(ct))).decode())
```
{% endcode %}

Pylingual extracted a `decoy.py` script, which contains a huge block of encoded data. The script then performs a series of complex operations to decode it, before decompressing the code and executing it. We can make a simple modification to make the script print out its contents instead of executing it to get the second stage.

{% code overflow="wrap" %}
```python
import time                                                                                                                                                                                                                                                                                                                                                                                                                         RED = "\033[91m"                                                                                                                                                                                                  GREEN = "\033[92m"                                                                                                                                                                                                YELLOW = "\033[93m"                                                                                                                                                                                               CYAN = "\033[96m"                                                                                                                                                                                                 MAGENTA = "\033[95m"                                                                                                                                                                                              BOLD = "\033[1m"                                                                                                                                                                                                  RESET = "\033[0m"                                                                                                                                                                                                                                                                                                                                                                                                                   print(f"{MAGENTA}==========================================================={RESET}")                                                                                                                                                                                                                                                                                                                                               print(RED + BOLD + """ 888888ba  dP   dP   dP 888888ba   88888888b 888888ba  dP dP                                                                                                                                 88    `8b 88   88   88 88    `8b  88        88    `8b 88 88                                                                                                                                                      a88aaaa8P' 88  .8P  .8P 88     88 a88aaaa    88     88 88 88                                                                                                                                                       88        88  d8'  d8' 88     88  88        88     88 dP dP                                                                                                                                                       88        88.d8P8.d8P  88     88  88        88    .8P                                                                                                                                                             dP        8888' Y88'   dP     dP  88888888P 8888888P  oo oo """ + RESET)                                                                                                                                                                                                                                                                                                                                                           print(f"{MAGENTA}==========================================================={RESET}")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 time.sleep(0.5); print(f"{YELLOW}[!]{RESET} you have been pwned by {RED}{BOLD}EVIL GANG{RESET}.")                                                                                                                 time.sleep(0.5); print(f"{YELLOW}[!]{RESET} we are {RED}{BOLD}EVIL GANG{RESET}. we are {RED}{BOLD}LEGION{RESET}.")                                                                                                
time.sleep(0.5); print(f"{YELLOW}[!]{RESET} in order to decrypt your {BOLD}FILES{RESET}... submit the {CYAN}{BOLD}SPECIAL FLAG{RESET}...")                                                                        
time.sleep(0.5); print(f"{YELLOW}[!]{RESET} which only {GREEN}{BOLD}REAL ELITE HACKERS{RESET} have.")                                                                                                             
time.sleep(0.5); flag = input(f"{CYAN}{BOLD}flag > {RESET}").encode()                                                                                                                                             
                                                                                                                                                                                                                  
check = len(flag) == 60                                                                                                                                                                                           
                                                                                                                                                                                                                  
if check:                                                                                                                                                                                                         
    consts = b'#&\x00\x19\x14 ... REDACTED FOR BREVITY ... \x17\x18/\x125\x00'
    for i in range(0, len(consts), 3):
        i1, i2, x = consts[i], consts[i+1], consts[i+2]
        if flag[i1] ^ flag[i2] != x:
            check = False

if not check:
    print(f"{RED}{BOLD}[XXXXXXXXXX] Your flag is WRONG. Prepare to get PWNED now!!!!!!!!{RESET}")

if check:
    print(f"{GREEN}[!]{RESET} apologies, PWN master... it seems you clearly have the correct flag, {GREEN}{BOLD}{flag}{RESET}")

import sys; sys.exit(1)

```
{% endcode %}

The script first performs a simple length check to ensure that the flag matches the expected length. The script also contains an equally-huge block of binary data `consts`, which is iterated over and extracted into three variables, `i1`, `i2`, and `x`. The script then takes the XOR output of `flag[i1]` and `flag[i2]` and checks it against the expected value stored in `x`. If the output doesnt match, a check flag is flipped, causing the script to fail. We can extract the constants out into a more readable format by making some modifications to the original script, like so

{% code overflow="wrap" %}
```python
consts = b'#&\x00\x19\x14 ... REDACTED FOR BREVITY ... \x1cS\x17\x18/\x125\x00'
with open("xor_pairs.txt", "a") as f:
    for i in range(0, len(consts), 3):
        i1, i2, x = consts[i], consts[i+1], consts[i+2]
        f.write(f"{i1},{i2},{x};")
print("Done")
```
{% endcode %}

This will output a new file (`xor_pairs.txt`), containing many groups of 3 numbers like this

<figure><img src="../../.gitbook/assets/image (511).png" alt=""><figcaption></figcaption></figure>

With the constants out in a separate file, we can now enumerate over the file and recover the original flag. To do so, we can invert the XOR check performed by the original script, such that we can recover one of the two flag characters. The logic of the script would therefore work something like this:

* If `flag[i1]` is known, recover `flag[i2]` with `x ^ flag[i1]`
* If `flag[i2]` is known, recover `flag[i1]` with `x ^ flag[i2]`
* If all 60 characters are known, exit the program

I encourage you to try your hand out at writing the script for this program yourself. As reference, this is the solve script that I used

<details>

<summary>Solve script <code>decode.py</code></summary>

{% code overflow="wrap" %}
```python
import time

with open("xor_pairs.txt", "r") as f:
	xor_pairs = f.read().split(";")

# Just to check that the file loaded correctly
print(type(xor_pairs), len(xor_pairs), xor_pairs[:4])

known_chars = ["_"] * 60
print(len(known_chars), known_chars[:8])

# Seed list with known characters
# We'll use these 6 characters to derive the next 60
known_chars[0] = "b"
known_chars[1] = "c"
known_chars[2] = "t"
known_chars[3] = "f"
known_chars[4] = "{"
known_chars[-1] = "}"

i = 0
count_known_chars = 0
while True and i < 3:
	repeat_flag = False
	for char in known_chars:
		if char == "_":
			repeat_flag = True
			break
		else:
			count_known_chars += 1

	print(f"Known characters: {known_chars}")
	print(f"Current cycle: {i}; Repeat flag: {repeat_flag}")
	if not repeat_flag:
		break


	for pair in xor_pairs:
		if pair == '': break
		i1, i2, x = [int(x) for x in pair.split(",")]
		if known_chars[i1] != "_":
			known_chars[i2] = chr(x ^ ord(known_chars[i1]))
		elif known_chars[i2] != "_":
			known_chars[i1] = chr(x ^ ord(known_chars[i2]))

	i += 1
	time.sleep(1)

print("Pray that the extraction script works...")
print(''.join(char for char in known_chars))

# Note: the flag itself contains underscores, so the script will run indefinitely
# But the script definitely works, after the 2nd cycle it will get the full flag :P
```
{% endcode %}

</details>

If your script is correct, you should get the original flag

<figure><img src="../../.gitbook/assets/image (512).png" alt=""><figcaption></figcaption></figure>

As you can see, the original flag contains underscores too, hence why the check fails. If you use a different special character as a filler, the script should work as intended

<figure><img src="../../.gitbook/assets/image (513).png" alt=""><figcaption><p>Replacing the placeholder underscore with a space makes the script work as intended</p></figcaption></figure>
