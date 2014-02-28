### Git Repo Structure
`Code\Examples` - examples and useful sketches
`Code\Library` - Meshwork library implementation
`External\Cosa` - latest subtree merged Cosa project sources, which are verified to work with Meshwork
`External\Tools\Junction` - a useful tool by Sysinternals to create NTFS junction points on Windows, which act like symlinks on Linux (see below)

### Initial Configuration
Meshwork depends on Cosa, so you first need to make sure you have Cosa in your Arduino Sketchbook. It should be placed under `<Sketchbook>\Hardware\Cosa`. To avoid copying it over and over again as you pull new Git updates you can use either Linux symlinks or the Junction tool to create a link: `<Sketchbook>\Hardware\Cosa` -> `<Meshwork>\External\Cosa`

After you have done this, and started your Arduino IDE, a bunch of new boards named Cosa XYZ should show up.

The Meshwork Examples should be placed as follows: `<Sketchbook>\Examples\Meshwork` -> `<Meshwork>\Code\Examples`

Finally, the Meshwork library is linked as follows: `<Sketchbook>\libraries\Meshwork` -> `<Meshwork>\Code\Library`

You can now try to open e.g. the `NetworkV1\Console\Console.ino` example in the IDE, choose e.g. `Cosa Arduino Uno (ATmega328)` board and compile against it.