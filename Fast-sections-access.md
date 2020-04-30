# What is this?
Sometimes you have a BaseSection object with other sections inside it. How to access the "subsections" fastest?
This is very simple! This project provides a fast and easy way to access this subsections :)

## Example
Suppose you have this YAML file:
```yaml
Name: David
Age: 20
Father:
  Name: Father
  Age: 50
  Father:
    Name: Paternal Grandfather
    Age: 90
  Mother:
    Name: Paternal Grandmother
    Age: 90
Mother:
  Name: Mother
  Age: 50
  Father:
    Name: Maternal Grandfather
    Age: 90
  Mother:
    Name: Maternal Grandmother
    Age: 90
```

## How to load to a `BaseSection` object?
See [Loading a YAML file to section](https://github.com/DavidNery/ConfigHelper/wiki/Load-a-configuration-from-file#loading-a-yaml-file-to-section). This is useful :)

## Fast access of subsections
Simply use a dot to a faster access of subsections in BaseSections. Example:
```java
public class Main {

	public static void main(String ...  args) throws FileNotFoundException, ConfigNotValid, SectionNotValid {
		PersonSection person = new PersonSection();
		new Person().loadToSection(person);
		
		// NOTE: sections are case sensitive!!!
		System.out.println(person.getString("Name")); // prints David
		System.out.println(person.getInt("Age")); // prints 20

		System.out.println(person.getString("Father.Name")); // prints Grandfather
		System.out.println(person.getInt("Father.Age")); // prints 50

		System.out.println(person.getString("Mother.Mother.Name")); // prints Maternal Grandmother
		System.out.println(person.getInt("Mother.Mother.Age")); // prints 90
	}

}
```