# Outline

Below is the outline of JSON object outputs for Python. Variables in < > characters will be replaced by the corresponding data. The expected results type is written in [ ] characters for each value, followed by a # character with any additional comments.

The `"pep"` and `"google"` values are booleans indicating whether all occurrences of that style element are compliant to the PEP 8 and Google style guide recommendations, respectively. Due to restrictions of the APIs utilized in this project, all occurrences of that style element must perfectly follow the style guides to be considered compliant. For example, if one class definition is named in `lowercase` instead of `CapWords`, then `"pep"` is `false` for the the class naming section.

See the [example output](#example) for more information.

```
{
  "<owner name>/<repo name>": {
    "node_id": [string],
    "name": [string],
    "full_name": [string],
    "owner": {
      "login": [string],
      "node_id": [string],
      "url": [string],
      "html_url": [string],
      "type": [string]
    },
    "private": [boolean],
    "html_url": [string],
    "url": [string],
    "size": [int],
    "language": [string or null],
    "organization": [JSON or null], # If Organization is not null, it will be formatted like Owner
    "repo_analysis": {
      "<local file path>": {
        "file_name": "__init__.py",
        "file_path": [string], # The local file path
        "sha": [string],
        "size": [int],
        "node_id": [string],
        "url": [string],
        "date_processed": [string], # The date and time this file was analyzed
        "analysis": {
          "naming": {
            "classes": {
              "occurrences": [int], # The number of class definitions in this file
              "pep": [boolean], # True if entire file is compliant to PEP 8. False otherwise
              "google": [boolean] # True if entire file is compliant to Google. False otherwise
            },
            "functions": {
              "occurrences": [int], # The number of function and method definitions in this file
              "pep": [boolean],
              "google": [boolean]
            }
          },
          "indentation": {
            "pep": [boolean],
            "google": [boolean],
            "errors": [JSON or null] {
              "<error code>": [int],
              "<error code>": [int]
            }
          },
          "tabs_vs_spaces": {
            "pep": [boolean],
            "google": [boolean],
            "errors": [JSON or null]
          },
          "line_length": {
            "pep": [boolean],
            "google": [boolean],
            "errors": [JSON or null]
          },
          "blank_lines": {
            "pep": [boolean],
            "google": [boolean],
            "errors": [JSON or null]
          },
          "imports": {
            "pep": [boolean],
            "google": [boolean],
            "errors": [JSON or null]
          },
          "file_encoding": null
        }
      }
    }
  }
}
```

# Example

Here is an example JSON output for two files in [rstojnic's lazydata repository](https://github.com/rstojnic/lazydata).

```JSON
{
  "rstojnic/lazydata": {
    "node_id": "MDEwOlJlcG9zaXRvcnkxNDU1NjI3NTc=",
    "name": "lazydata",
    "full_name": "rstojnic/lazydata",
    "owner": {
      "login": "rstojnic",
      "node_id": "MDQ6VXNlcjcyODk4Nzg=",
      "url": "https://api.github.com/users/rstojnic",
      "html_url": "https://github.com/rstojnic",
      "type": "User"
    },
    "private": false,
    "html_url": "https://github.com/rstojnic/lazydata",
    "url": "https://api.github.com/repos/rstojnic/lazydata",
    "size": 241,
    "language": "Python",
    "organization": null,
    "repo_analysis": {
      "./pyfiles/lazydata/master/lazydata/cli/commands/init.py": {
        "file_name": "init.py",
        "file_path": "./pyfiles/lazydata/master/lazydata/cli/commands/init.py",
        "sha": "0a6f546ec34da16e49cbd6a0f5eda3ba06c6a158",
        "size": 539,
        "node_id": "MDQ6QmxvYjE0NTU2Mjc1NzowYTZmNTQ2ZWMzNGRhMTZlNDljYmQ2YTBmNWVkYTNiYTA2YzZhMTU4",
        "url": "https://api.github.com/repos/rstojnic/lazydata/git/blobs/0a6f546ec34da16e49cbd6a0f5eda3ba06c6a158",
        "date_processed": "2018-09-06 18:35:28.793316",
        "analysis": {
          "naming": {
            "classes": {
              "occurrences": 1,
              "pep": true,
              "google": true
            },
            "functions": {
              "occurrences": 1,
              "pep": true,
              "google": true
            }
          },
          "indentation": {
            "pep": true,
            "google": true,
            "errors": null
          },
          "tabs_vs_spaces": {
            "pep": true,
            "google": true,
            "errors": null
          },
          "line_length": {
            "pep": false,
            "google": false,
            "errors": {
              "E501": 1
            }
          },
          "blank_lines": {
            "pep": false,
            "google": false,
            "errors": {
              "E302": 1
            }
          },
          "imports": {
            "pep": true,
            "google": true,
            "errors": null
          },
          "file_encoding": null
        }
      },
      "./pyfiles/lazydata/master/lazydata/storage/remote.py": {
        "file_name": "remote.py",
        "file_path": "./pyfiles/lazydata/master/lazydata/storage/remote.py",
        "sha": "4059832bc2dcedc81c32f75a6d1079f87e2bfb4a",
        "size": 6904,
        "node_id": "MDQ6QmxvYjE0NTU2Mjc1Nzo0MDU5ODMyYmMyZGNlZGM4MWMzMmY3NWE2ZDEwNzlmODdlMmJmYjRh",
        "url": "https://api.github.com/repos/rstojnic/lazydata/git/blobs/4059832bc2dcedc81c32f75a6d1079f87e2bfb4a",
        "date_processed": "2018-09-06 18:35:33.239445",
        "analysis": {
          "naming": {
            "classes": {
              "occurrences": 3,
              "pep": true,
              "google": true
            },
            "functions": {
              "occurrences": 11,
              "pep": true,
              "google": true
            }
          },
          "indentation": {
            "pep": true,
            "google": true,
            "errors": null
          },
          "tabs_vs_spaces": {
            "pep": true,
            "google": true,
            "errors": null
          },
          "line_length": {
            "pep": false,
            "google": false,
            "errors": {
              "E501": 14
            }
          },
          "blank_lines": {
            "pep": false,
            "google": false,
            "errors": {
              "E302": 1,
              "E303": 3
            }
          },
          "imports": {
            "pep": false,
            "google": false,
            "errors": {
              "E401": 1,
              "E402": 2
            }
          },
          "file_encoding": null
        }
      }
    }
  }
}
```