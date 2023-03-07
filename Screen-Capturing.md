# Full-size screenshots

For years I have relied on Google Chrome's dev tools to handle most of my screen shot needs. This tool has been invaluable. I do not trust extensions to perform this task and suspect a popular screen shot extension I used around 2014 became malignant/adware. This experience prompted me to inspect extension source code more carefully and alerted me to how little vetting happens in most plug-in/extension ecosystems. Thus, this feature being natively provided is part of what makes it invaluable.

1. Open develop tools (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>i</kbd>)
2. Open command menu (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>p</kbd>)
3. Search "screen"
4. Select "Capture full size screenshot"

Sometimes a full size screenshot attempt will fail for a variety of reasons. Either there is a "sticky" feature that needs to be removed from the DOM, or (I suspect) some kind of overflow issue. Often I'm unable to fully resolve these scenarios, but often I can get what I need too.

Beginning in 2023, Chrome has removed this feature! It can be re-enabled via `chrome://flags` (search for "screen"), but its future looks grim. [More in this video](https://www.youtube.com/watch?v=Vb7RWghyUG4). Here is the [merge to delete the feature from 7 Feb 2023](https://chromium-review.googlesource.com/c/chromium/src/+/4198648).