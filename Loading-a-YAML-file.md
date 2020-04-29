# This page has two sections:
1. [Loading a YAML file to object](#loading-a-yaml-file-to-object)
2. [Loading a YAML file to section](#loading-a-yaml-file-to-section)

## Loading a YAML file to object
Is very simple to load a YAML file to an object. Follow the instructions below

1. Create a class that extends the `me.davidnery.confighelper.types.yaml.YAMLConfiguration` class
2. \(Optional) Define the file name (with full or relative path) in constructor (default name is `config.yml`)
3. \(Optional) Define if the file allow replace another if already exists a another file with same name in specified directory
4. Create attributes in your class with the same type and name (case insensitive) with the YAML file and with annotation `@YAMLKey`
5. Load the config :)

----

Complicated? See below:
```java
import me.davidnery.confighelper.types.yaml.YAMLConfiguration;
import me.davidnery.confighelper.annotations.yaml.YAMLKey;

public class Person extends YAMLConfiguration {

	@YAMLKey
	public String name;
	
	@YAMLKey
	public int age;
	
	public MyYAMLObject() {
		// The first parameter is the config file name (with relative or full path)
		// The second parameter is if config can be replaced if already exists
		super("/usr/me/Desktop/person.yml", true);
	}

}
```

### YAML file:
```yaml
Name: David
Age: 20
```

### To load:
```java
public class Main {

	public static void main(String ...  args) throws FileNotFoundException, ConfigNotValid, IncompatibleKeyType {
		Person person = new Person();
		person.load();
		
		System.out.println(person.name); // prints "David"
		System.out.println(person.age); // prints 20
	}

}
```
**NOTE:** I recommend you to use the singleton design pattern in your YAMLConfigurations or similar


## Loading a YAML file to section
This load the file to a section project-object (a Hashmap<String, Object> with keys and values)

### Instructions:
1. Create a class that extends the `me.davidnery.confighelper.models.sections.BaseSection` class
2. Load the config :)

Very simple, no!?

----

See an example:
```java
import me.davidnery.confighelper.models.sections.BaseSection;

public class PersonSection extends BaseSection {}
```

### YAML file:
```yaml
Name: David
Age: 20
```

### To load:
```java
public class Main {

	public static void main(String ...  args) throws FileNotFoundException, ConfigNotValid, SectionNotValid {
		PersonSection person = new PersonSection();
		new Person().loadToSection(person);
		
		// NOTE: sections are case sensitive!!!
		System.out.println(person.getString("Name", "No name found")); // prints the correspondent value for "Name" key or "No name found" if section not contains the "Name" key
		System.out.println(person.getInt("Age", -1)); // prints the correspondent value for "Age" key or -1 if section not contains the "Age" key
	}

}
```