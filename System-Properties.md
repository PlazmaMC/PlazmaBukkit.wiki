# Plazma System Properties
These system properties can be set when you start your server allowing for the configuration of various settings.

> [!IMPORTANT]
Setting flags for the JVM can alter how it operates and the same goes for the Plazma server.   
If you are unsure about what a flag does, it is recommended that you **do not use it.**

## How they work
System properties are set when you start your server.
You can add system properties between `java` and `-jar`.

For example, if you want to apply `Plazma.iKnowWhatIAmDoing` system properties,   
the following commands apply the properties to Plazma.
```bash
java -DPlazma.iKnowWhatIAmDoing -jar plazma.jar
```

`-D` serves to inform the JVM that the following values are system properties.   
Where a system property is stated as unset, setting it as true will work to enable it.

> [!WARNING]
Some of the Plazma system properties contain a `.` character in their name.   
When using **Windows Powershell**, these will require wrapping in quotes. i.e. `"-DPlazma.iKnowWhatIAmDoing"`

## System Property References

### `Plazma.iKnowWhatIAmDoing`
* **Type**: `Boolean`
* **Default**: `false`

Determines whether to suppress the warnings displayed at the start of the Plazma.

### `Plazma.aggressiveOptimize`
* **Type**: `Boolean`
* **Default**: `false`

Determine if the default applied configuration optimization can affect gameplay.   
When enabled, the server becomes faster and safer, but it can have a big impact on gameplay.