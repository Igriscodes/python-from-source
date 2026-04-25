# python-from-source
For compiling Python, you need to install the **full suite of development dependencies** before you ever run `./configure`. 

When you build from source, Python checks your system for various libraries (SSL, SQLite, Tkinter, LZMA, etc.). If they aren't there, it simply finishes the build without those features.

### 1. Install "The Works" (Dependencies)
On Ubuntu/Debian/Linux Mint, run this command to grab everything Python typically needs to be "complete":

```bash
sudo apt update
sudo apt install -y build-essential libssl-dev zlib1g-dev \
libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev \
libgdbm-dev libdb5.3-dev libbz2-dev libexpat1-dev liblzma-dev \
libffi-dev tk-dev uuid-dev libgdbm-compat-dev tzdata
```

---

### 2. The "Complete" Build Sequence
Once those are installed, navigate to your Python source folder and use these specific flags to ensure a high-quality, full-featured installation:

```bash
# 1. Clean up previous failed attempts
make clean

# 2. Configure with optimizations
# --enable-optimizations makes Python ~10-20% faster (but takes longer to build)
# --with-lto enables Link Time Optimization
./configure --enable-optimizations --with-lto

# 3. Build using all available CPU cores
make -j$(nproc)

# 4. Install
# Use altinstall so you don't break your operating system's default python
sudo make altinstall
```

---

### 3. How to verify it's "Complete"
After `make` finishes (before you even install), look at the end of the terminal output. Python will explicitly list any modules it **failed** to build under a header like:
`The following modules found by detect_modules() in setup.py have not been built:`

If that list is empty (or only contains things you don't care about, like NIS), your installation is truly complete.
