# Evan's VardaJV shader library
Hi, I've put together a repository for my favourite ISF shaders that are compatible with [Varda VJ](https://github.com/im-knots/varda).

Some of the shaders had to undergo some conversion to get the bindings to go from ShaderToy/ISF shader editor to the correct rust bindings for Varda.
No edits have been made to comments or the actual logic of each shader.

The source for these shaders is a combination of:
- [Shadertoy](https://www.shadertoy.com/)
- [ISF shader editor](https://editor.isf.video/)

# Example Images
<table>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_173812.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_173854.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_173911.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_173931.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_173948.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174008.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174032.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174051.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_174118.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174204.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174218.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174232.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_174316.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174340.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174354.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174409.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_174426.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174445.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174504.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174523.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_174627.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174657.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174715.png" width="300"></td>
    <td><img src="Example%20Images/Screenshot_20261212_174730.png" width="300"></td>
  </tr>
  <tr>
    <td><img src="Example%20Images/Screenshot_20261212_174743.png" width="300"></td>
  </tr>
</table>

# How to use
## Option 1
It is as simple as cloning this repository to wherever you store your shaders.
If you have an existing directory that you store your external shaders in, just clone into there and Varda will search recursively for these.

> Note: For a custom shader directory you must specify in Varda's flags when running. eg. `--shader-dir=./varda-shaders` or `--shader-dir=<whatever>`

Run this in whichever directory you keep your shaders:
```bash
git clone https://github.com/realevanhughes/varda-shader-library.git
```

## Option 2
If you want to have them automatically show up, continue with these instructions.
### Linux
```bash
cd ~/.local/share/varda/shaders
git clone https://github.com/realevanhughes/evan-varda-library.git
```

### Mac
```bash
cd ~/Library/Application Support/Varda/Shaders
git clone https://github.com/realevanhughes/evan-varda-library.git
```

### Windows
```bash
cd %APPDATA%\Varda\Shaders
git clone https://github.com/realevanhughes/evan-varda-library.git
```
# Licensing
No changes have been made to attribution contained within each .fs shader.
Most of the shaders are under Creative Commons Attribution-NonCommercial-ShareAlike so please make sure to adhere to the requirements.

If you have made a shader, it is contained within this repository in a way you do not like, please raise it as an issue and I will get back to you ASAP. Ideally it would stay, so I'm flexible on amendments to the shader or it's metadata.

# Adding a shader
I'm open to adding more shaders if people are interested, please make sure to open an issue or PR depending.
In the issue/PR make sure to add a screenshot or video to make the process quicker for you. **Only shaders under an open-source license will be accepted.**
