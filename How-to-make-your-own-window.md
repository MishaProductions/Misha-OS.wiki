1. Create a class in the Misha-OS/Gui/Apps
2. Make the class inherit Window.
3. In the constructor, you can configure the window like this:
`this.Text = "Sample Window";`
`this.BackgroundColor = Color.ForestGreen;`
4. To add the window to the desktop add this code into the startmenu.cs constructor:
`AddApp(new SampleWindow());`
Make sure to replace SampleWindow with your class name.
5. Click run in visual studio and your new window should appear on the startmenu.