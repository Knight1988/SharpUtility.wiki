# MEF Hot Swap

We can add, delete, update plugin while the program is running

After add/delete a plugin. We can call Recompose() method to update the runner.

First. We drop a dll into plugin folder then call.

    runner.Recompose();
    actual = runner.DoSomething(); // Return "Lib1"

Then we drop a second dll into plugin folder

    runner.Recompose();
    actual = runner.DoSomething(); // Return "Lib1 Lib2"

