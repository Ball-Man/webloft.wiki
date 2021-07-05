# Configuration and structure
Webloft requires one specific configuration file, called `index.yaml`, which will be used to create the main pages of the website. However, webloft websites usually have a showcase of what we call *projects*. The name "project" comes from the original purpose of webloft, which is: making personal websites/portfolios.

With this in mind, a "project" is any concrete job a person has worked on, eventually obtaining a final product (if you're a game developer, every game you worked on is a project, for instance).

For this reason webloft's resulting websites usually follow this structure:
* index.html
* contacts.html
* projects.html
* project1/
    * index.hmtl
* project2/
    * index.html
* ...

`index.html` is simply the home page. `contacts.html` is a special page used only to list a person's contacts (social networks, etc.), basically a *Contact us* page.

`projects.html` is an index page for all the projects. Basically, the main way to access the projects' subdirectories (`project1/`, `project2/`, ...). Each project has a subdirectory and an index page, where a gallery of images can be shown alongside a detailed description of the specific project.

## Configuration files
In order to start creating a website with webloft a single file is needed, `index.yaml`. All the configuration files will be YAML so in case anyone needs it [here](https://en.wikipedia.org/wiki/YAML) is the wikipedia page describing the format.

The `index.yaml` file is responsible for containing all the information that will generate `index.html` and `contacts.html`. `projects.html` is generated automatically based on the projects found (continue reading to know more about this).

### index.yaml
This file is the only mandatory one in webloft projects, and is responsible for the generation of `index.html` and `contacts.html`.

Here you can see an example of how Sherlock Holmes might have filled his index file:
```yaml
name: Sherlock Holmes
description: 'Definitely the **best** detective you can dream of.'
contacts:
  - name: Address
    display: 221B Baker Street
```
As you can see, the index file is mainly filled with pairs, `key: value`. `name`, `description`and `contacts` are the most common fields, but they're not the only ones.

Here's a complete description of the currently supported fields:
| key                    | value description                                                                                                                                                                                                                                                                                                                     |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                 | The main website's name. If it's a personal website, the correct value will probably be something like `Name Surname` (eg. `name: Sherlock Holmes`).                                                                                                                                                                                  |
| `description`          | A general description, displayed in `index.html`. The content of this field is essentially the home page of the website. It supports **markdown syntax**, but newlines and some characters are a bit funky inside YAML files. If you want to write markdown freely you should probably see the `description_file` field (read below). |
| `description_file`     | When writing the full description inside the YAML field `description` is uncomfortable, this field can be used instead. The value should specify a filename that will be read and used as main description, overriding/overwriting the `description` field (eg. `description_file: desc.md`).                                         |
| `logo`                 | The website's logo image (default: `logo.png`, if the file is not found, no logo is used). (eg. `logo: beautiful_logo.png`). The logo will be display in the navbar in some templates and will be used as favicon.                                                                                                                    |
| `contacts`             | This field is one of the responsible ones in the generation of `contacts.html`. It's content **must** be a list. A more detailed description can be found in the next section of this wiki.                                                                                                                                           |
| `contacts_description` | A written paragraph that will be put alongside the list of contacts specified by `contacts` (hence, this is the other main field in the generation of `contacts.html`). Note that this field **does not** support markdown.                                                                                                           |
| `projects_header`      | Title shown in `projects.html`. By default `Projects`. Overriding this can be helpful for additional customization or localization.                                                                                                                                                                                                   |
| `contacts_header`      | Title shown in `contacts.html`. By default `Contacts`. Works the same as `projects_header`.                                                                                                                                                                                                                                           |

#### `contacts` field
The value of `contacts` **must** be a list. Specifically, this is an example of the required format:
```yaml
contacts:
  - name: Twitter
    url: https://twitter.com/ballman_fm
    display: @ballman_fm
  - name: Email
    display: franc dot mistri at gmail dot com
  - ...
```
The result will be something like this:
* Twitter: [@ballman_fm](https://twitter.com/ballman_fm)
* Email: franc dot mistri at gmail dot com

Each contact entry has to follow this format (in the example above, there are two entries in total). This is a complete description:
| key       | Value description                                                                                            |
|-----------|--------------------------------------------------------------------------------------------------------------|
| `name`    | The name of the contact (the name of the social, etc.), *mandatory*.                                         |
| `display` | The displayed text for the contact. If `url` is missing, this will be shown without any hypertext links.     |
| `url`     | The URL at which the contact should be pointing. If `display` is missing, this URL will be shown completely. |

### Projects (project.yaml)
...

## Build
When the all the configuration files are ready, a build can be obtained by simply using the `webloft` command:
```bash
webloft [path]
```
If `index.yaml` is in the current directory, the `path` argument is not required. Otherwise, `path` should lead to a directory containing the index file.

In alternative, the module itself can be called:
```bash
# This does the exact same thing as calling webloft directly
python -m webloft [path]
```

The `webloft` command accepts a couple of console arguments. For an overview call `webloft -h`.

The built files can be found in a newly created `dist/` directory. The build is ready to be deployed to a web server of choice. Note that due to how files are organized, opening the files locally will lead to unexpected behavior. In order to correctly view the website deploy it to a web server or [preview it using Python's built in HTTP server](https://docs.python.org/3/library/http.server.html#http-server-cli).