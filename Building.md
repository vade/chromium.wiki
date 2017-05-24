Building is a huge fucking pain in the ass.

First, you need to follow the google instructions for building chrome. See 

https://chromium.googlesource.com/chromium/src/+/master/docs/mac_build_instructions.md

Once you get depot tools and fetch chrome, you need to instead switch to this repo rather than googles.



Notes:

use args.gn to build a release. Args has consisted of :

# Build arguments go here. Examples:
#  is_component_build = false
is_debug = false
#   symbol_level = 0
#   remove_webcore_debug_symbols = true

is_official_build = true
enable_remoting=false
# See "gn args <out_dir> --list" for available build arguments.


Anytime you switch tags / branch, do a gclient sync.

To build with Xcode, use gn get out/Default --ide=xcode

WAIT 3 fucking hours for a clean build. 