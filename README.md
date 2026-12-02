# EXp_03_-Entity-Student-and-build-a-CRUD-operations-using-Spring-Boot-Hibernate-Configuration
## NAME :CLARISSA K

## REG NO:212224230047



## AIM:
To develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a Student entity using Spring Data JPA (Hibernate).

## ALGORITHM:
1) Create a Spring Boot project with Spring Web, Spring Data JPA, MySQL Driver, and Lombok.
   
2) Configure the MySQL database and Hibernate in application.properties.

3) Create the Student Entity with @Entity and @Id.

4) Create StudentRepository by extending JpaRepository<Student, Integer>.

5) Create StudentController and map it to /students.

6) Implement POST /students to add a student.

7) Implement GET /students to retrieve all students.

8) Implement GET /students/{name} to retrieve a student by name.

9) Implement PUT /students/{id} to update a student.

10) Implement DELETE /students/{id} to delete a student.

11) Test all CRUD operations using Postman and verify the data in MySQL.

## PROGRAM CODE

### pom.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.1.0</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.example</groupId>
	<artifactId>studentcrud</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name/>
	<description/>
	<url/>
	<licenses>
		<license/>
	</licenses>
	<developers>
		<developer/>
	</developers>
	<scm>
		<connection/>
		<developerConnection/>
		<tag/>
		<url/>
	</scm>
	<properties>
		<java.version>25</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
		</dependency>
		<dependency>
			<groupId>com.mysql</groupId>
			<artifactId>mysql-connector-j</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

</project>

```

## application.properties
```
spring.application.name=student
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true


```
## Student.java
```
package com.example.studentcrud.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter
@Setter
public class Student {

    @Id
    private int id;
    private String name;
    private String dep;
    private int age;

    public Student(){

    }
    public Student(String name, String dep, int age){
        this.name=name;
        this.dep=dep;
        this.age=age;
    }
}


```



## StudentRepository.java
```

package com.example.studentcrud.repository;

import com.example.studentcrud.entity.Student;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface StudentRepository extends JpaRepository<Student,Integer> {
    Optional<Student> findByName(String name);
}

```
## StudentController.java
```
package com.example.studentcrud.controller;
import com.example.studentcrud.entity.Student;
import com.example.studentcrud.repository.StudentRepository;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/students")
public class StudentController {
    private final StudentRepository repository;
    public StudentController(StudentRepository repository){
        this.repository=repository;
    }

    @PostMapping
    public Student addstudent(@RequestBody Student student){
        return repository.save(student);
    }
    @GetMapping
    public List<Student> getstudent(){
        return repository.findAll();
    }
    @GetMapping("/{name}")
    public Student getStudentByName(@PathVariable String name){
        return repository.findByName(name).orElse(null);
    }
    @PutMapping("/{id}")
    public Student updateStudent(@PathVariable int id, @RequestBody Student student){
        Student existingstudent = repository.findById(id).orElse(null);
        if(existingstudent!=null){
            existingstudent.setName(student.getName());
            existingstudent.setDep(student.getDep());
            existingstudent.setAge(student.getAge());
            return repository.save(existingstudent);
        }
        return null;
    }
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable int id){
        repository.deleteById(id);
        return "Student deleted Successfully";
    }
}
```

## StudentcrudApplication.java
```


package com.example.studentcrud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentcrudApplication {

	public static void main(String[] args) {
		SpringApplication.run(StudentcrudApplication.class, args);
	}

}

```
### OUTPUT:
# POST:
<img width="1440" height="900" alt="ex03(post)" src="https://github.com/user-attachments/assets/7ed74074-9e8c-46a9-8e76-e48eb494d8a3" />

# GET:
findAll:
<img width="1440" height="900" alt="ex03(get)" src="https://github.com/user-attachments/assets/3c11920a-ef39-4a64-8141-54cc67335a5e" />

findByName:
<img width="1440" height="900" alt="ex03(getname)" src="https://github.com/user-attachments/assets/a829095c-f4b6-4d97-8c77-4b24991ceb7e" />

# PUT:
<img width="1440" height="900" alt="ex03(put)" src="https://github.com/user-attachments/assets/51496736-1907-49ac-866f-c727a81609af" />

# DELETE:
<img width="1440" height="900" alt="ex03(delete)" src="https://github.com/user-attachments/assets/4ff1bc46-f29e-4deb-8db0-8ae8cc1f659c" />

# SQL:
<img width="1440" height="900" alt="ex03(sql)" src="https://github.com/user-attachments/assets/8942ca7b-c88b-41f8-b5d8-ade1dd8c4c97" />

Result:
Thus, the Spring Boot application was successfully developed to perform CRUD (Create, Read, Update, Delete) operations on the Student entity using Spring Data JPA (Hibernate).

