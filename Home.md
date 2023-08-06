Welcome to the WordMarkUpCleanUp wiki!

This VBA code can be pasted into Microsoft Word to cleanup the copy and paste formatting from chatGPT.

You can make a macro available to every document on Microsoft Word for Mac by saving it in the Normal Template (Normal.dotm). When you save a macro in the Normal Template, it becomes available every time you start Word or create a new document.

Here are the steps:

1. Press `Fn + ALT + F11` (or `Option + F11` for some versions) to open the VBA editor.
2. In the Project window, you will see a list of open Word documents and templates. Find and click on "Normal" or "Normal.dotm". If you can't see it, make sure Project Explorer is visible (`View > Project Explorer`).
3. Right-click on "Normal" or "Normal.dotm" and select `Insert > Module` to create a new module in the Normal Template.
4. Paste the macro code into this new module.
5. Press `CMD + S` to save, and `CMD + Q` to close the VBA editor.

Now the macro will be available in all Word documents. You can run it by pressing `Tools > Macro > Macros (or ALT + F8)`, select your macro from the list, and click `Run`.

Please note that while macros can be very helpful, they can also be a security risk, so make sure that any code you are using is from a trustworthy source and you understand what it does. Always remember to backup your Normal.dotm file before making any changes, as corruption of this file can cause problems with Word. The location of this file is usually in the user's Library folder under `~/Library/Application Support/Microsoft/Office/User Templates/`.