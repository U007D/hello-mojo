This is my first "serious" Mojo commit.  I did write a "Hello, world!" Mojo program perhaps about a year and a half ago, but Mojo was in such an early state, the documentaion was poor; I couldn't even figure out what MAX was and how it differed from Mojo.  It's still early days for Mojo, but it's now mature enough to get moving with.

Install `uv` if you don't have it:
brew install uv

Activate virtual environment :(
uv venv && source .venv/bin/activate.fish

Install Mojo if it's not:
uv pip install mojo --prerelease allow

Run (jitted; no binary artifact):
mojo hello.🔥

Debug build (defaults to -O0):
mojo debug hello.🔥

Release build (defaults to -O3):
mojo build hello.🔥
