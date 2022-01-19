I have long felt this topic, especially as an `.ico` file, is underdocumented. I have tried more than once to research and create an `.ico` file using native Microsoft tooling, but it is always underwhelming to the point of falling back on a free generator. While this generally works, I feel a more professional solution should exist for such a base file.

I have never found any documentation suggesting this was ever a native Photoshop capability, but peers have spoken of third-party extensions as if they were native.

## Inspection

### Visual Studio

To at least explore the contents of an existing `.ico` file, you can use Visual Studio (not Visual Studio Code). I suspect the `.ico` tooling in Visual Studio is legacy and was developed to help C++ programmers ship their software with an icon. As such, it produces transparent icons that are more like GIF than PNG (at sizes <= 48 pixels). I could not determine a way to overcome this, which is why I don't use the tool for icon generation. However, for inspection it is still convenient, as it is otherwise difficult to tell what sizes make up a particular `.ico` file.

To use, simply open the `.ico` file with Visual Studio. In 2022 you do not need a project.

## Creation

### Visual Studio

The following works for Visual Studio 2022:

1. Create or open an existing project. I created a new C# "Console App" that I named "Icon Creator."
2. Under the "Solution Explorer" panel, select the project ("Solution 'IconCreator'") with the Visual Studio icon next to it
2. Navigate to Project > Add New Item...
3. Select "Icon File"
4. Click "Add"

In my opinion, this is a poor editor for 2022. You can paste from Photoshop, but Visual Studio attempts to set transparency seemingly where white exists, and applying jagged edges.