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

[**Logging**][logging-computing] is the process of making information from code available to a developer or user in order to help them more easily evaluate whether the software is behaving correctly. It is an essential part of software development, aiming to make the debugging process more straightforward, and also a useful part of [software testing][testing] and [maintenance](software_maintenance), aiming to provide users with information that they can report to developers or maintainers alongside unusual software behaviour. In a world where more and more software is (continuously) running in the cloud, logging can sometimes be the only way that a developer or maintainer can find out information that will help them understand how an application or (more likely) a mixture of applications is exhibiting strange behaviour.

### Considerations

Key aspects of logging include:

- **Auditing** - logging creates a record of every time a piece of software is run, with a good log containing relevant information to document software behaviour given particular input conditions.
- **Real-time information processing** - particularly for software that runs for long periods or software that is "always on", logging can be an invaluable tool for a user or maintainer to be able to view the current state of a running job.
- **Detecting bugs** - logging can help with identifying exactly where a problem has occurred in the code, by ensuring that relevant information is added to a log whilst software is running.
- **Central recording** - logging can act as a central location for multiple modules in software, or even different pieces of software, to display relevant information about jobs that have just completed or are currently in progress.

## What is error reporting?

### Description

**Error reporting** is the process by which a software writer informs a software user that something has failed to function within the software, usually via an [**error message**][error-message]. Error messages can be reported in different ways, e.g. via logging, via output to a standard stream (e.g. when using a command line interface), via a dialog box when using a graphical user interface, and so on. Other ways of reporting errors include [core dumps][core-dump] and [stack traces][stack-trace].

Error reporting is closely linked to [**exception handling**][exception-handling], as errors are often (but not always) exceptional scenarios in software. An exceptional scenario may not necessarily be an error as such, especially if it can be recovered from by for example resorting to a default setting.

### Considerations

Key aspects of error reporting include:

- Ensuring that unexpected behaviour in software is caught and reported.
- Ensuring that the process of catching the error allows the software to [exit gracefully][graceful-exit] and does not cause unnecessary problems to the machine running the software.
- Storing information about the state of the software when an error occurs, and reporting this in an understandable format to the user.
- Being aware of how imported libraries or modules report errors and incorporating this into the software that is using these libraries.

## Why is it important to log messages and report errors in a meaningful way?

### Description

Software which does not report information back to a user about its state is more opaque. Error handling and reporting is an important part of this. A developer such as a [research software engineer](research_software_engineer) should consider the following:

- Are any logs created by the software accessible to either a user, developer or maintainer?
- Does the code we develop handle all plausible errors in a correct manner?
- Are errors reported in a manner that gives the user of the software enough information to report it to a developer?
- Is there an obvious location for users to report errors in software?

If software silently dies for no reason, or worse, causes an error that renders a user's machine into a state which requires some form of recovery, then this reduces the user's trust in the software.

### Considerations

Having logging and error reporting for our software is crucial for several reasons.

- Logging gives developers, maintainers and users information about the current state of a running job in a piece of software, increasing the understanding of what is happening in the software and the confidence that it is behaving as intended.
- The act of logging encourages developers to consider what information about the state of a running job should be made available to a user.
- Logging allows a developer, maintainer or user the ability to look through a log of information about a run that has completed rather than requiring the user to be receiving and interpreting information in real time.
- Error reporting in a meaningful manner should allow a developer or maintainer to be able to pinpoint where within the software's code an error has occurred and what the state of any parameters that caused the error was at the time.
- Error reporting with meaningful messages will improve a user's confidence that software will behave appropriately under testing and experimental work.  
- The act of writing meaningful error messages encourages developers to consider what might go wrong in all aspects of software they write and results in them writing better software, enabling better research.

## What types of logging and error reporting exist?

### Description

The type of logging and error reporting used in software depends upon the choice of programming language or domain for the software. Occasionally the choice of programming language may be affected by its robustness and error reporting under the hood.

#### Logging

Logging is available in different domains; to take some examples, see what is available in [Python][logging-python], [C++][logging-c++-boost], [R][logging-R-cran-logger], [Julia][logging-julia], [C#][logging-c#] and [Java][logging-java] 

#### Error reporting

Error reporting in different domains: [Python][errors-python], [C++][errors-c++], [R][errors-R-trycatchlog], [Julia][errors-julia], [C#][errors-c#] and [Java][errors-java].

### Considerations

- What built-in facilities are available for logging within a particular language, or are the best examples reliant on third-party libraries?
- What basic structure does the language have for reporting errors, and how easy is it to extend it to cover error cases which may be unique to the software being written?

## How do we log code?

### Description

The act of writing log messages is particular to the software that is being written, and there are often multiple stages to what a logging solution might look like. When prototyping code as a software engineer it may be more straightforward to simply use print statements in order to speed up the development work.

#### Informal printing

Simple printing out of various important aspects of calculations performed by a piece of software or the current state of certain variables within the software can often be sufficient to help during the initial development process.

#### Using a logger

Once software is out of an initial development phase, consideration should be given as to how messages it is currently printing to the console ought to be captured and stored for future reference.

### Solutions

The following should be done when logging:

- Logging should have different levels. Log messages should be classified into categories e.g. "Information" (INFO), "Warning" (WARN), "Error" (ERROR), "Debug" (DEBUG), with each of these growing in how many messages are written to them (i.e. everything in "Warning" is repeated in "Error", and so on), and either separated into different log files or clearly marked within a single log file for ease of separating out e.g. "Information" from "Debug" via the use of searching tools.
- These levels, especially the ERROR level, can also be split up into e.g. low-level, medium-severity, high-severity, depending on the nature of the error (see example below).
- Logging should be time-stamped. In particular, if logging messages are coming from different places, it should be clear when and from where the message originated.
- Logging should by default not report too much information, particularly if there is a real-time aspect, memory considerations or required performance levels within the code.

Take the example of reading in a config file as part of updating configuration settings. The default flow could be

- Load configuration file from disk
- Update the internal defaults for each setting specified in the file
- Allow edits to the configuration
- Save the updated configuration to file

In this case, you might log the following information from the above flow

- You would log as INFO that the config was being changed
- If the configuration file was missing, log this as INFO (it's not an error, as the software has internal defaults)
- If the configuration file exists but is misisng content, log this as WARN (perhaps it's an old config from an earlier release)
- If a setting is incorrect but can be handled (e.g. something set out of bounds that could be adjusted to the minimum or maximum), log as an ERROR (low-level).
- If a setting is incorrect and cannot be handled directly, so the software resorts to the default config value, this could be logged as an ERROR (medium-severity).
- If an error cannot be recovered from but doesn't cause a crash (e.g. the software is unable to write or save the updated configuration file), this could be logged as an ERROR (high-severity)
- Finally, if the software crashes due to exceptional circumstances, an exit handler can be used to capture any [traceback][traceback-python] and this can be added to the log.

DEBUG logging should be used when investigating errors, and should be set up so that as much useful information as possible is available to the investigator. It should never be set as the default logging level as the process of writing out information is often processor- or memory-intensive and hurts performance.

## How do we report errors?

### Description

Reporting errors is dependent upon the syntax of the programming language chosen, but in most cases some form of `try - catch` structure should be used. For example, in Python, imagine we have a function 

```python
def check_sign(val):
    if val > 0:
        print(f'Value: {val} is positive.')
    elif val == 0:
        print(f'Value: {val} is zero.')
    else:
        print(f'Value: {val} is negative.')
```

A `try - except` can be used in conjunction with it to check the value being passed has a sensible type:

```python
try:
    check_sign(val)
except TypeError as err:
    print('Val is not a number')
    print(f'The run-time error is: {err}')
    exit(0)
```

In this example, the software catches the error and exits the program.

In a real-world example some of the print statements here would be part of a logging system.

### Considerations

- Consider whether an error is serious enough to warrant immediately exiting the program, or whether it is possible to continue with some loss of functionality. If it is possible to continue, log the "error" as a warning so that the developer / user are aware of it.
- Each error should be reported with enough information for it to be reproducible.

### Solutions

The following should be done when reporting errors:

- Any errors that are encountered during development should either have messages that are clear enough so that a user can understand what they may have done wrong, or should be caught and reported to a user using language the user can understand.
- Ensure in particular that anything that requires an API or internet connection has an understandable error message displayed when a connection fails or is temperamental.
- [Testing][testing] should ensure that all declared error cases are covered, where possible.


{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a glossary and a suggested list of tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}

[logging-computing]: https://en.wikipedia.org/wiki/Logging_(computing)
[error-message]: https://en.wikipedia.org/wiki/Error_message
[exception-handling]: https://en.wikipedia.org/wiki/Exception_handling
[core-dump]: https://en.wikipedia.org/wiki/Core_dump
[stack-trace]: https://en.wikipedia.org/wiki/Stack_trace
[graceful-exit]: https://en.wikipedia.org/wiki/Graceful_exit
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
[testing]: ./testing_software
[traceback-python]: https://docs.python.org/3/library/traceback.html
