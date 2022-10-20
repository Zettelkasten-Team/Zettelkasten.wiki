# Troubleshooting

## Improving font rendering on Linux
On Linux if the fonts aren't rendering well, as advised in an [SE thread](https://unix.stackexchange.com/questions/360697/arch-java-ugly-font-bug) the following line can be added to the .bashrc file to potentially improve rendering:

```
export _JAVA_OPTIONS='-Dawt.useSystemAAFontSettings=on'
```