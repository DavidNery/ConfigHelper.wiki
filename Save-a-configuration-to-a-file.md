# This page has two sections:
1. [Save a object configuration to a file](#save-a-object-configuration-to-a-file)
2. [Save a section object to a file](#save-a-section-object-to-a-file)

## Save a object configuration to a file
Also is very simple to save a configuration object to a file. Lookthe instructions below

1. Create a class that extends the `me.davidnery.confighelper.types.yaml.YAMLConfiguration` class
2. \(Optional) Define the file name (with full or relative path) in constructor (default name is `config.yml`)
3. \(Optional) Define if the file allow replace another if already exists a another file with same name in specified directory
4. Create attributes with `@YAMLKey` annotation in your class with the same type and name (in this case, case sensitive) that would you like in file
5. Save the config :)

----

Complicated? See below:
```java
import me.davidnery.confighelper.types.yaml.YAMLConfiguration;
import me.davidnery.confighelper.annotations.yaml.YAMLKey;
import me.davidnery.confighelper.annotations.yaml.YAMLSection;

public class Person extends YAMLConfiguration {

	@YAMLKey
	public String name = "David";
	
	@YAMLKey
	public int age = 20;

	@YAMLKey
	@YAMLSection
	public Person father = new Person("Father", 50);

	@YAMLKey
	@YAMLSection
	public Person mother = new Person("Mother", 50);
	
	public Person() {
		// The first parameter is the config file name (with relative or full path)
		// The second parameter is if config can be replaced if already exists
		super("/usr/me/Desktop/person.yml", true);
	}

	private Person(String name, int age) {
		this.name = name;
		this.age = age;
	}

}
```

### To save:
```java
public class Main {

	public static void main(String ...  args) throws IOException {
		Person person = new Person();
		// You can modificate the attributes
		// Example: person.name = "Alex";
		person.save();
	}

}
```

This result in a file like this:
```yaml
name: David
age: 20
father:
  name: Father
  age: 50
mother:
  name: Mother
  age: 50
```

## Save a section object to a file
This save the content of class that extends `BaseSection` to a file

1. Create a class that extends the `me.davidnery.confighelper.types.yaml.YAMLConfiguration` class
2. \(Optional) Define the file name (with full or relative path) in constructor (default name is `config.yml`)
3. \(Optional) Define if the file allow replace another if already exists a another file with same name in specified directory
4. Save the section :)

----

See:
```java
import me.davidnery.confighelper.types.yaml.YAMLConfiguration;

public class MyConfig extends YAMLConfiguration {

	public MyConfig() { super("/usr/me/Desktop/section.yml", true); }

}
```

### To save:
```java
public class Main {

	public static void main(String ...  args) throws IOException {
		BaseSection mySection = /* my section */;
		new MyConfig().saveFromSection(mySection);
	}

}
```