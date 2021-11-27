Welcome to the Zettelkasten wiki!

# Obtaining program
Visit the [Releases page](https://github.com/sjPlot/Zettelkasten/releases) from this repository to get the latest release for your operating system.

# Running program
## Windows
Launch the .jar or .exe file downloaded as noted in the [[acquisition section|Home#Obtaining program]]. More than one instance can be launched to run simultaneously.

# [[Main window]]
## [[Main window file menu|Main window#File menu]]

## [[Main window preferences menu|Preferences]]

# Troubleshooting

## Improving font rendering
On linux if the fonts aren't rendering well, as advised in an [SE thread](https://unix.stackexchange.com/questions/360697/arch-java-ugly-font-bug) the following line can be added to the .bashrc file to potentially improve rendering:

```
export _JAVA_OPTIONS='-Dawt.useSystemAAFontSettings=on'
```