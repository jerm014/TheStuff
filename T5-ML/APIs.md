# Project: APIs
----

## Resources

**As references**:

* [Requests: HTTP for Humans](https://requests.readthedocs.io/en/latest/)
* [SWAPI, the Star Wars API](https://swapi.dev/documentation)
* [GitHub REST API endpoints for users](https://docs.github.com/en/rest/users/users)
* [SpaceX-API](https://github.com/r-spacex/SpaceX-API)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* How to use the Python package `requests`
* How to make HTTP GET requests
* How to handle rate limits
* How to handle pagination
* How to fetch JSON resources
* How to manipulate data from an external service
## Requirements

### General

* Your files will be run with `python3` and use `requests`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable

The answers to these tasks come from live services, so the output changes over time and none is shown here. When this project was done (June 2025) the public SWAPI server had an expired certificate, which is why the SWAPI requests are made with `verify=False`.

## Tasks
---
### 0. Ships by passenger count

By using the [Swapi API](https://swapi.dev/documentation), create a method that returns the list of ships that can hold a given number of passengers:

- Prototype: `def availableShips(passengerCount):`
- Don't forget the pagination
- If no ship is available, return an empty list
- Ships whose passenger count is unknown or not a number count as holding 0

```
$ cat 0-main.py
#!/usr/bin/env python3
"""
Test file
"""
availableShips = __import__('0-passengers').availableShips
ships = availableShips(4)
for ship in ships:
    print(ship)
$ ./0-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/apis`
- File: `0-passengers.py`


---
### 1. Home planets of sentient species

By using the [Swapi API](https://swapi.dev/documentation), create a method that returns the list of names of the home planets of all sentient species:

- Prototype: `def sentientPlanets():`
- Don't forget the pagination
- A species is sentient if `sentient` appears in its `classification` or `designation` attribute
- The repo's solution returns each planet once, sorted by name

```
$ cat 1-main.py
#!/usr/bin/env python3
"""
Test file
"""
sentientPlanets = __import__('1-sentience').sentientPlanets
planets = sentientPlanets()
for planet in planets:
    print(planet)
$ ./1-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/apis`
- File: `1-sentience.py`


---
### 2. GitHub user location

By using the [GitHub API](https://docs.github.com/en/rest/users/users), write a script that prints the location of a specific user:

- The user is passed as the first argument of the script, with the full API URL, for example `./2-user_location.py https://api.github.com/users/<username>`
- If the user doesn't exist, print `Not found`
- If the status code is `403`, print `Reset in X min` where `X` is the number of minutes from now until the value of `X-Ratelimit-Reset`
- Your code should not be executed when the file is imported (you should use `if __name__ == '__main__':`)

```
$ ./2-user_location.py https://api.github.com/users/<username>
<location of the user>
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/apis`
- File: `2-user_location.py`


---
### 3. First launch

By using the [SpaceX API](https://github.com/r-spacex/SpaceX-API), write a script that displays the first launch with this information:

- Name of the launch
- The date (in local time)
- The rocket name
- The name (with the locality) of the launchpad

Format: `<launch name> (<date>) <rocket name> - <launchpad name> (<launchpad locality>)`

The repo's solution reads the upcoming launches, sorts them by `date_unix` and shows the earliest one. It looks up the rocket and the launchpad by id.

Your code should not be executed when the file is imported (you should use `if __name__ == '__main__':`)

```
$ ./3-first_launch.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/apis`
- File: `3-first_launch.py`


---
### 4. Launches per rocket

By using the [SpaceX API](https://github.com/r-spacex/SpaceX-API), write a script that displays the number of launches per rocket:

- Use the launches and rockets endpoints
- All launches should be taken into consideration
- Each line should contain the rocket name and the number of launches separated by `: ` (format below in the example)
- Order the result by the number of launches in descending order
- If multiple rockets have the same amount of launches, order them by alphabetic order (A to Z)
- Your code should not be executed when the file is imported (you should use `if __name__ == '__main__':`)

```
$ ./4-rocket_frequency.py
<rocket name>: <launch count>
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/apis`
- File: `4-rocket_frequency.py`
