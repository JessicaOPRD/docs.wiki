# Full-size screenshots

For years I have relied on Google Chrome's dev tools to handle most of my screen shot needs. This tool has been invaluable. I do not trust extensions to perform this task and suspect a popular screen shot extension I used around 2014 became malignant/adware. This experience prompted me to inspect extension source code more carefully and alerted me to how little vetting happens in most plug-in/extension ecosystems. Thus, this feature being natively provided is part of what makes it invaluable.

1. Open develop tools (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>i</kbd>)
2. Open command menu (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>p</kbd>)
3. Search "screen"
4. Select "Capture full size screenshot"

Beginning in 2023, Chrome has removed this feature! It can be re-enabled via `chrome://flags` (search for "screen"), but its future looks grim. [More in this video](https://www.youtube.com/watch?v=Vb7RWghyUG4). Here is the [merge to delete the feature from 7 Feb 2023](https://chromium-review.googlesource.com/c/chromium/src/+/4198648).

## Tricky cases

Sometimes a full size screenshot attempt will fail for a variety of reasons. Some cases are listed below:

| Case | Description |
| - | -
| Sticky elements | Elements that stay fixed in place often screen shot poorly in full-screen captures. I will sometimes try to fix them in place, but often the best solution is to delete them from the DOM.
| Frames | I struggle to capture CodePen full-screen captures due to what I think is a dynamic `iframe`, where content is captured via `srcdoc` attribute. So far I haven't found a fix for this. I suspect the problem is that many iframes are positioned absolutely with set width and height, and the screen capture calculates accordingly.