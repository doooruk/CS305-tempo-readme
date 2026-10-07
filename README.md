# tempo : a terminal time tracker

tempo is a lightweight command-line time tracker for those who log or bill hours against projects. A tool you will be happy to bring to your employer.

You start a timer with a project name, stop it when you are done, and ask for a report. Everything is stored on your own computer. It can also be used from Python.

Note : The package is installed as tempo-cli, but the command you type is tempo.

## Install

You need Python 3.10 or newer to use the tool : 

    pip install tempo-cli

To check if the tool has been installed correctly : 

    tempo --version

## Usage

Start a timer, stop it, and see your report using terminal : 

    tempo start thesis
    tempo stop
    tempo report

The report shows today only. For a wider view, use one of these in your terminal : 

    tempo report -w
    tempo report -m
    tempo report --since 7d

The first shows this week, the second this month, and the third the last seven days. To list every project name you have used, run tempo tags. It can query detailed time statistics for long and complicated sessions.

If you see "session already running", it means that an earlier timer was never stopped. To stop it, you need to run tempo abort to discard it. To keep its hours instead, give the real end time : 

    tempo stop --at '5pm friday'

## Things to Know

Your data is private, only available to you, and is stored in a folder called .tempo in your home directory. If you want to change that with the TEMPO_HOME setting, do it before your first run. Otherwise tempo starts a new empty database, and your old data stays in the old folder.

Important note : the command `tempo import` does not remove duplicates. Run it with `--dry-run first`.

Important note : Specific times like 9:15am and day or month names work in English only. Dates like 2026-01-04 and 24-hour times work everywhere. Windows has not been tested though, but we are working on that.

## Python Usage

    from tempo import Tempo

    with Tempo() as t:
        t.start("thesis")
        t.stop()
        print(t.report(since="7d").total_seconds)

## Maintainers & How to collaborate.

Maintainers : 
Doruk Bilge (github.com/doooruk)

If you want to collaborate, share your experiences, or want to work in this project with me, I advise you to email to : dbilge@umass.edu. 
However, you can welcome to : 
- Clone the repository and create a new branch: $ git checkout https://github.com/doooruk/tempo -b name_for_new_branch.
- Make changes and test.
- Submit Pull Request with comprehensive description of changes.

# Acknowledgements : 
Thanks for reading this README!

