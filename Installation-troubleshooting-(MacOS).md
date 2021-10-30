
[Official installation troubleshooting docs](http://tidalcycles.org/docs/troubleshoot/troubleshoot_macos)

* Is git installed?
  * check with `git --version`
  * https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
* Is xcode-cli installed?
  * check with `xcode-select -p`
  * if it is not installed, install with `xcode-select --install`
* Is Haskell installed (with ghcup)?
  * https://www.haskell.org/ghcup/
* Is SuperCollider installed?
  * https://supercollider.github.io/download
* Is SuperDirt installed inside SuperCollider?
  * execute (shift+enter) in SuperCollider: `Quarks.checkForUpdates({Quarks.install("SuperDirt", "v1.7.2");thisProcess.recompile()})`
  * if it doesn't work, check if git is installed
* Is SuperCollider started?
* Does SuperCollider use your audio output that you’re using in the Audio MIDI Setup?
* Did you update environment variables for cabal? 
  * if you're using bash: 
`. "$HOME/.ghcup/env"`
`echo '. $HOME/.ghcup/env' >> "$HOME/.bashrc"`
  * if you're using zsh: 
`. "$HOME/.ghcup/env"`
`echo '. $HOME/.ghcup/env' >> "$HOME/.zshrc"`
* If you use an M1 mac, using stack instead of cabal might work (you might not need it)
  * http://tidalcycles.org/docs/troubleshoot/troubleshoot_macos#installing-via-stack-rather-than-cabal

