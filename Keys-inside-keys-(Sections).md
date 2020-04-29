# Objects with sections
Sometimes you have a file like this:
```yaml
Name: David
Age: 20
Father:
  Name: Father
  Age: 50
Mother:
  Name: Mother
  Age: 50
```

What do at this moment?  
Also is very simple to load a YAML file with sections to an object. Follow the instructions below

1. Create a class that extends the `me.davidnery.confighelper.types.yaml.YAMLConfiguration` class
2. \(Optional) Define the file name (with full or relative path) in constructor (default name is `config.yml`)
3. \(Optional) Define if the file allow replace another if already exists a another file with same name in specified directory
4. Create attributes in your class with the same type and name (case insensitive) with the YAML file and with `@YAMLKey` annotation
5. Create a attribute in you class that's represent the section and put the `@YAMLSection` annotation in it
6. Load the config :)

----

Complicated? See below:
```java
import me.davidnery.confighelper.types.yaml.YAMLConfiguration;
import me.davidnery.confighelper.annotations.yaml.YAMLKey;
import me.davidnery.confighelper.annotations.yaml.YAMLSection;

public class Person extends YAMLConfiguration {

	@YAMLKey
	public String name;
	
	@YAMLKey
	public int age;

	@YAMLKey
	@YAMLSection
	public Person father;

	@YAMLKey
	@YAMLSection
	public Person mother;
	
	public Person() {
		// The first parameter is the config file name (with relative or full path)
		// The second parameter is if config can be replaced if already exists
		super("/usr/me/Desktop/person.yml", true);
	}

}
```

### To load:
```java
public class Main {

	public static void main(String ...  args) throws FileNotFoundException, ConfigNotValid, IncompatibleKeyType {
		Person person = new Person();
		person.load();
		
		System.out.println(person.name); // prints "David"
		System.out.println(person.age); // prints 20

		Person father = person.father;

		System.out.println(father.name); // prints "Father"
		System.out.println(father.age); // prints 50

		Person mother = person.mother;

		System.out.println(mother.name); // prints "Mother"
		System.out.println(mother.age); // prints 50
	}

}
```