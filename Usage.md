### Class SettingUtils.SettingsFile:
###### This is the package's main class and is what will be used for the bulk of the file I/O.

##### Example usage for writing to a previously nonexistent file:

    // Creates a new file:
    SettingsFile file = new SettingsFile("file.txt");

    // Adds a string key/value pair:
    file.Add("key1", "value1");

    // Changes the value from the key/value pair added above:
    file.EditValue("key1", "newValueText", Mode.Replace);

    // Changes the key from the key/value pair added above:
    file.EditKey("key1", "newKeyText");

    // Adds an object key/value pair:
    file.Add(123, true);

    // Saves and closes the file:
    file.Save();
    file.Close();

The class will accept any file extension that is text-based (not binary).

##### Example usage for editing a file that already exists:

    // Opens an existing file:
    SettingsFile file = SettingsFile.Open("file.txt");

    // Gets the key from the key/value pair at index 0:
    Console.WriteLine(file[0].Key); // Output: key1

    // Outputs all the file's keys:
    foreach (var key in file.Keys) 
    {
        Console.WriteLine(key);
    }

    // Outputs all the file's values:
    foreach (var val in file.Values) 
    {
        Console.WriteLine(val.Text);
    }

    // An overload of Save() that closes the file after saving when 'true' is given:
    file.Save(true);

This is a very short introduction.  There is much more, including key/value pair formatting, encryption, and other key/value pair tools. The full how-to is in the package's XML documentation, so go ahead and give it a try!
