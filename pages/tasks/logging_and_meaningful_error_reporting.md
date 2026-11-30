---
title: Logging and meaningful error reporting
description: How to use logging and write meaningful error messages
contributors: ["Andrew Gait"]
page_id: logging_and_meaningful_error_reporting
related_pages:
  tasks: [testing_software, software_maintenance]
quality_indicators: [internal_cohesion_ok, maintainability_index_ok]
keywords: ["logging", "error reporting", "exception handling", "code testing"]
stages: [development, quality_assurance, use_evaluation, maintenance]
roles: [researcher_who_codes, research_software_engineer, research_software_user]

---

## What is logging?

### Description

[**Logging**][logging-computing] is the process of making information from code available to a developer or user in order to help them more easily evaluate whether the software is behaving correctly. It is an essential part of software development, aiming to make the debugging process more straightforward, and also a useful part of software testing and maintenance, aiming to provide users with information that they can report to developers or maintainers alongside unusual software behaviour. In a world where more and more software is (continuously) running in the cloud, logging can sometimes be the only way that a developer or maintainer can find out information that will help them understand how an application or (more likely) a mixture of applications is exhibiting strange behaviour.

### Considerations

Key aspects of logging include:

- **Auditing** - logging creates a record of every time a piece of software is run, with a good log containing relevant information to document software behaviour given particular input conditions.
- **Real-time information processing** - particularly for software that runs for long periods or software that is "always on", logging can be an invaluable tool for a user or maintainer to be able to view the current state of a running job.
- **Detecting bugs** - logging can help with identifying exactly where a problem has occurred in the code, by ensuring that relevant information is added to a log whilst software is running.
- **Central recording** - logging can act as a central location for multiple modules in software, or even different pieces of software, to display relevant information about jobs that have just completed or are currently in progress.

## What is error reporting?

### Description

**Error reporting** is often referred to by the more technical term [**exception handling**][exception-handling], and it is the process of cataloguing and displaying to a user or developer the behaviour of software that would cause it to function incorrectly.

### Considerations

Key aspects of error reporting include:

- Ensuring that unexpected behaviour in software is caught and reported
- Ensuring that the process of catching the error allows the software to exit gracefully and does not cause unnecessary problems to the machine running the software
- Storing information about the state of the software when an error occurs, and reporting this in an understandable format to the user
- Being aware of how imported libraries or modules report errors and incorporating this into the software that is using these libraries

## Why is it important to log messages and report errors in a meaningful way?

### Description

Software which does not report information back to a user about its state is more opaque. Error handling and reporting is an important part of this. A developer such as a research software engineer (link) should consider the following:

- Are any logs created by the software accessible to either a user or a developer / maintainer?
- Does the code we develop handle all plausible errors in a correct manner?
- Are errors reported in a manner that gives the user of the software enough information to report it to a developer?
- Is there an obvious location for users to report errors in software?

UP TO HERE

If we are unable to demonstrate that our software fulfils these criteria, why would anyone use it?

### Considerations

Having logging and error reporting for our software is crucial for several reasons.

- reason 1
- reason 2
- reason 3

## What types of logging and error reporting exist?

### Description

Logging and error reporting in general often depends upon the choice of programming language or domain.

As we have already seen, testing code involves checking whether it behaves as expected.
There are two main types of testing: [**functional testing**][functional-testing] and [**non-functional testing**][non-functional-testing].
Each type addresses different aspects of the software’s performance and quality and can be achieved via different tests.
Both should be used when testing our software.

#### Logging

Logging

#### Error reporting

Error reporting

### Considerations


## How do we log code?

### Description

how do we log code

#### Informal printing

Informal printing...

#### Using a logger

Using a logger...

### Solutions

How to do things

## How do we report errors?

### Description

How do we report errors

### Considerations

Benefits of reporting errors

### Solutions

How to do this

{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a glossary and a suggested list of tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}

[logging-computing]: https://en.wikipedia.org/wiki/Logging_(computing)
[exception-handling]: https://en.wikipedia.org/wiki/Exception_handling
[logging-python]: https://docs.python.org/3/library/logging.html
[logging-c++-boost]: https://www.boost.org/doc/libs/latest/libs/log/doc/html/index.html
[logging-R-cran-logger]: https://cran.r-project.org/web/packages/logger/vignettes/Intro.html
[logging-julia]: https://docs.julialang.org/en/v1/stdlib/Logging/
[logging-c#]: https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/overview?tabs=command-line
[logging-java]: https://docs.oracle.com/en/java/javase/11/docs/api/java.logging/java/util/logging/package-summary.html
[errors-python]: https://docs.python.org/3/tutorial/errors.html
[errors-c++]: https://isocpp.org/wiki/faq/exceptions
[errors-R-trycatchlog]: https://cran.r-project.org/web/packages/tryCatchLog/vignettes/tryCatchLog-intro.html
[errors-julia]: https://docs.julialang.org/en/v1/manual/control-flow/#Exception-Handling
[errors-c#]: https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/exception-handling
[errors-java]: https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html
