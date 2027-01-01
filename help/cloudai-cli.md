# Check your CloudAI-CLI installation

Run `cloudai version` in a terminal. Look for the version, commit and build time. This checks the local installation without querying AWS.

## If you see “command not found”

On macOS or Linux, open the directory where you extracted or built the binary. Run `./cloudai version`.

- **That works.** Your shell couldn't find the binary by name. Move it to a directory on your `PATH`, then try the original command from a different directory.
- **The file is missing.** Check that you extracted the archive and that the executable is named `cloudai`. See the [installation instructions](https://github.com/marko-durasic/CloudAI-CLI#readme) for the release and Go install options.

## If the version is different from the one you installed

Run `command -v cloudai` to see which copy your shell uses. Compare its location with the one you just installed. You can check the available versions on the [releases page](https://github.com/marko-durasic/CloudAI-CLI/releases).


[Web version](https://www.markodurasic.com/help/cloudai-cli/)
