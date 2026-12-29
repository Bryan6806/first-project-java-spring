# My First Spring Boot Web App

Exercise 16, Task 1: *First two Spring Framework apps*

---

## 1. Overview

This is my first Spring Boot application. It is a small web app that runs on my own computer and answers two addresses in the browser:

| Address | What you see |
|---|---|
| `http://localhost:8080/` | A plain text message from a controller |
| `http://localhost:8080/greeting?name=Bryan` | An HTML page that says **Hello, Bryan!** and shows the Vistula logo |

The goal of the task was to learn how to create a Spring Boot project, write a controller, understand the `@ResponseBody` annotation, and return a real HTML page (a *view*) following the MVC pattern.

---

## 2. Tech Stack

| Tool | Version | Role |
|---|---|---|
| Java (JDK) | 17 (target) | Programming language |
| Spring Boot | 4.2.0 | Application framework with a built-in Tomcat server |
| Spring Web | from Spring Boot | Controllers and HTTP handling |
| Thymeleaf | from Spring Boot | Fills HTML pages with data from the controller |
| Lombok | from Spring Boot | Added as required by the task (not used in the code yet) |
| Maven Wrapper | Maven 3.9.11 | Build tool |
| IntelliJ IDEA Community | – | IDE |

The project was generated on [start.spring.io](https://start.spring.io) with these settings:

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 4.2.0 (latest non-snapshot) |
| Group | `pl.edu.vistula` |
| Artifact | `first-project-java-spring` |
| Package name | `pl.edu.vistula.firstprojectjavaspring` |
| Packaging | Jar |
| Java | 17 |
| Dependencies | Spring Web, Lombok, Thymeleaf |

---

## 3. How to Run

1. Open the `first-project-java-spring` folder in IntelliJ IDEA (`File → Open`).
2. Wait for Maven to finish loading the dependencies.
3. Open `FirstProjectJavaSpringApplication` and click **Run ▶**.
4. Wait for `Tomcat started on port 8080` in the Run console.
5. Open `http://localhost:8080/` or `http://localhost:8080/greeting?name=YourName` in a browser.

Or from a terminal in the project folder (Windows):
```powershell
.\mvnw.cmd spring-boot:run
```

![Application started on port 8080](screenshotsjava/03-tomcat-started.png.png)

---

## 4. Project Structure

```text
first-project-java-spring/
├── pom.xml
└── src/main/
    ├── java/pl/edu/vistula/firstprojectjavaspring/
    │   ├── FirstProjectJavaSpringApplication.java   ← starts the app
    │   └── controller/
    │       └── HelloController.java                 ← my controller
    └── resources/
        ├── application.properties
        ├── static/images/
        │   └── vistula.png                          ← image shown on the page
        └── templates/
            └── greeting.html                        ← Thymeleaf view
```

![Project structure in IntelliJ IDEA](screenshotsjava/02-project-structure.png.png)

Files in `static/` are sent to the browser as they are, and the folder name is not part of the address: `static/images/vistula.png` is available at `/images/vistula.png`. Files in `templates/` are processed by Thymeleaf before they are sent.

---

## 5. The Controller

```java
@Controller
public class HelloController {

    @GetMapping("/")
    @ResponseBody
    public String hello() {
        return "Hello Vistula, in my first Spring controller.";
    }

    @GetMapping("/greeting")
    public String greeting(@RequestParam(name = "name", required = false, defaultValue = "World") String name,
                           Model model) {
        model.addAttribute("name", name);
        return "greeting";
    }
}
```

| Part | Meaning |
|---|---|
| `@Controller` | This class handles requests from the browser. By default, the text it returns is treated as the **name of an HTML view**. |
| `@GetMapping("/")` | Run this method when the browser opens `/`. |
| `@ResponseBody` | For this method only: send the returned text **directly** to the browser instead of looking for a view. |
| `@RequestParam(...)` | Read `?name=...` from the address. If it is missing, use `"World"`. |
| `Model` | Carries data from the controller to the HTML page. |
| `return "greeting"` | Show the view `templates/greeting.html`. |

### Endpoint 1: plain text from `/`

![Text returned by the hello() method](screenshotsjava/04-hello-root.png.png)

---

## 6. Understanding `@ResponseBody`

At first the class used `@RestController`, and `/` worked. When I changed it to `@Controller` (needed for the HTML page), `/` stopped working and returned **500 Internal Server Error** (a Whitelabel Error Page).

**Why?** With `@Controller`, Spring treats every returned `String` as the name of a template. It tried to find a template called *"Hello Vistula, in my first Spring controller."*, which does not exist. Adding `@ResponseBody` to the `hello()` method fixed it, because it tells Spring to send that text as the response body.

The rule to remember:

```text
@RestController  =  @Controller  +  @ResponseBody on every method
```

| Annotation | Returned String is… | Typical use |
|---|---|---|
| `@RestController` | the response itself (text / JSON) | REST APIs |
| `@Controller` | the name of an HTML view | web pages (MVC) |
| `@Controller` + `@ResponseBody` | the response itself, for that method only | mixing pages and plain responses |

---

## 7. The View (MVC)

`src/main/resources/templates/greeting.html`:
```html
<!DOCTYPE HTML>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Getting Started: Serving Web Content</title>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
</head>
<body>
<p th:text="'Hello, ' + ${name} + '!'" />
<p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas vestibulum dignissim malesuada.
</p>
<img th:src="@{/images/vistula.png}" width="600" height="600"/>
</body>
</html>
```

- `${name}` reads the value the controller put into the `Model`.
- `@{/images/vistula.png}` builds the link to the image in the `static` folder.

This is the **MVC** pattern in practice:

| Part | In this project |
|---|---|
| **M**odel | `Model` with the attribute `name` |
| **V**iew | `greeting.html` |
| **C**ontroller | `HelloController.greeting()` |

### Endpoint 2: `/greeting?name=Bryan`

The name from the address appears in the first line, and the Vistula logo is loaded from the `static` folder:

![Hello, Bryan! with the Vistula logo](screenshotsjava/07-greeting-name.png.png)

Without `?name=...` (`http://localhost:8080/greeting`), the same page shows **Hello, World!**, because `defaultValue = "World"` is used.

---

## 8. Problems I Ran Into

| Problem | Cause | Solution |
|---|---|---|
| Maven sync failed with `org/apache/maven/project/ProjectUtils` | The Maven Wrapper from Initializr used Maven **3.10.3**, which my IntelliJ version could not load | Changed `distributionUrl` in `.mvn/wrapper/maven-wrapper.properties` to Maven **3.9.11** |
| `/` returned error 500 after switching to `@Controller` | The returned text was treated as a view name | Added `@ResponseBody` to `hello()` |
| The image file was called `vistula.png.png` | Windows hides file extensions, so renaming added a second `.png` | Renamed it to `vistula.png` while copying into the project |
| `<img>` was placed outside `<body>` | Copy-paste mistake | Moved it inside `<body>`, where visible page content belongs |
| `Cannot find template location: classpath:/templates/` warning on the first run | The `templates` folder did not exist yet | Created `src/main/resources/templates` (the warning was not an error) |

---

## 9. What I Learned

- How to generate a Spring Boot project and open it in IntelliJ IDEA.
- How a controller maps browser addresses to Java methods with `@GetMapping`.
- The difference between `@Controller`, `@RestController` and `@ResponseBody`.
- How to read values from the address with `@RequestParam` and pass them to a page with `Model`.
- How Thymeleaf builds an HTML page and where static files such as images belong.
- What HTTP 404 and 500 mean while testing an application.

---

## Author

**Bryan Muhammad Fikar Soekotjo**
Student ID: 76991 · Vistula University, Warsaw
Course: Java Programming · Exercise 16, Task 1
