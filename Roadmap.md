## Alpha-versions (Linux and MacOS)
### V0.1.7
* `autocommitt start` : activate ollama server, installs ollama if not present
* `autocommitt gen` : generates commit messages
* `autocommitt stop`: deactivate ollama server

### V0.1.8
*  improved error handling
* `autocommitt use`  : use any specific model
* `autocommitt list` : lists all available models in tabular format
* `autocommitt rm`   : remove any specific model


### V0.1.9
* `autocommitt gen` `-p` `--push` : auto push the changes
* `autocommitt gen` `-e` `--edit` : editable commit messages
* `autocommitt history` `-n` `--limit` : view commit history