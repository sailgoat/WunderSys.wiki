Note: this page is in development, currently porting the basics from [https://dl.dropboxusercontent.com/u/6980966/ServersideSystem/installation.html](https://dl.dropboxusercontent.com/u/6980966/ServersideSystem/installation.html)
# Installation
Download the latest WunderSys.xml release [here](https://github.com/tynil/WunderSys/releases) and log onto Achaea with Mudlet 2.1 or higher.

Using the Package Manager install the WunderSys.xml file.

Use the alias `winstall confirm`

If you use Concoctions do `wconfig usetransmutation` false, if Transmutation then `wconfig usetransmutation` true.

# Profiles
* `wshow` - Displays your existing and current profiles.
* `wconfig profile new <profile_name>` - Add a new profile. Fails if the profile name already exists
* `wconfig profile delete <profile_name>` - Delete a profile.
* `wconfig profile copy <source_profile> <dest_profile>` - Copy the settings from one profile into another
* `wconfig profile copyclass <source_class>` - Copy the settings from one class to your current class.
* `swp <profile_name>` - Switch profiles
* `defup <profile_name>` - Switch profiles and raise defup defences.

Typically, you'll want to create a new profile. Configure your keepup/defup defences (`wshow keepup/defup`). Then move your priorities around in `wshow defprio`.