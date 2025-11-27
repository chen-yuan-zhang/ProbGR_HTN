# Setting Up PANDA Framework Tools

This guide helps you set up the external PANDA tools required to use `pandaPIpgrRepairVerify`.

## Status

✅ **pandaPIparser** - Successfully built and placed in project root  
✅ **pandaPIgrounder** - Successfully built and placed in project root  
❓ **pplanner** - Not yet attempted (see below)

## What's Installed

### pandaPIparser (✅ Ready)
Location: `/home/polaris/pandaPIpgrRepairVerify/pandaPIparser`

Dependencies installed:
- bison
- flex  
- gengetopt

Test it:
```bash
./pandaPIparser --help
```

### pandaPIgrounder (✅ Ready)
Location: `/home/polaris/pandaPIpgrRepairVerify/pandaPIgrounder`

Successfully built with all dependencies:
- C++20 compiler (g++)
- cpddl library (with boruvka, opts, bliss)
- h2-fd-preprocessor
- gengetopt, unzip

Test it:
```bash
./pandaPIgrounder --help
```

## pandaPIgrounder Setup Options

The grounder has complex dependencies including:
- C++20 compiler
- cpddl library (which depends on boruvka, opts, bliss)
- h2-fd-preprocessor
- Various system libraries

### Option 1: Use Pre-built Binaries (Recommended)
Check if PANDA provides pre-built binaries:
- https://github.com/panda-planner-dev/pandaPIgrounder/releases

### Option 2: Docker Container
Use the PANDA Docker image if available:
```bash
docker pull pandaplanner/panda
```

### Option 3: Complete Build (Advanced)
Required additional dependencies:
```bash
# Already installed: bison, flex, gengetopt, unzip
# Still needed for grounder:
sudo apt install -y \
    g++-11 \
    libc++-dev \
    libc++abi-dev
```

Then unzip bliss manually in `cpddl/third-party/` and rebuild.

## pandaPIplanner Setup

The planner (e.g., `pplanner` or `pandaPIengine`) needs to be obtained from:
- https://github.com/panda-planner-dev (check repositories)
- Or use a different HTN planner that supports PANDA's `.pgr` format

## Alternative: System-Wide Installation

If you manage to build all tools, you can install them system-wide:
```bash
sudo cp pandaPIparser /usr/local/bin/
sudo cp pandaPIgrounder /usr/local/bin/
sudo cp pplanner /usr/local/bin/
```

Then they'll be available from anywhere.

## Quick Test Once Everything Is Ready

Try the example verification:
```bash
cd /home/polaris/pandaPIpgrRepairVerify
./pandaPIparser --help  # Should work now
# ./pandaPIgrounder --help  # Once built
# ./pandaPIpgrRepairVerify cyk example-verify/domain-pfile01.psas example-verify/sas_plan
```

## Current Project Structure

```
pandaPIpgrRepairVerify/
├── pandaPIparser          ✅ (21MB executable, ready to use)
├── pandaPIgrounder        ✅ (3.7MB executable, ready to use)
├── pplanner               ❓ (needs obtaining)
├── build/
│   └── pandaPIpgrRepairVerify  (your main executable)
├── example-pgr/
└── example-verify/
```

## Next Steps

1. Try to find pre-built binaries for pandaPIgrounder
2. Or attempt the full build following the grounder's README
3. Get a compatible PANDA planner
4. Run the example scripts to verify everything works

## Resources

- PANDA Framework: https://panda-planner-dev.github.io/
- Parser: https://github.com/panda-planner-dev/pandaPIparser
- Grounder: https://github.com/panda-planner-dev/pandaPIgrounder
- Contact PANDA developers if you need help with their tools
