# Setup 

## Prerequisites

Make sure that the following prerequisites are successfully installed on your machine:

- Java - [Download & Install Java](https://www.java.com/en/download/manual.jsp). Download Java based on
  your operating system (JDK 11, 17 and 19 are fine to use).
- Maven - [Download & Install Maven](https://maven.apache.org/download.cgi). Choosing the latest version will suffice.
- Python - [Download & Install Python](https://www.python.org/downloads/). Python 3.7+ is required.
- Joern - Please see the [joern](https://github.com/joernio/joern) repository for more details on installing joern.
- GraphViz - [Download & Install GraphViz](https://graphviz.org/download/source/). Used to generate layout program

## Environment Variable & PATH Setup

Ensure the relevant environment variables are set properly:

- `JAVA_HOME`
- `MAVEN_HOME`
- `joern`

`dot`, `joern`, `maven`, `java` and `python` must also be part of your system PATH variable to use this program.

<p align="center">
<img src="https://user-images.githubusercontent.com/72267229/232142652-07b7703c-3bde-489b-9435-496379e3b3ba.png">
<p align="center"> Fig. 1 Example Environment Variable Setup on Windows</p>   
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/72267229/232143741-67dd34da-c264-4439-b037-8e1d1919f572.png" align="center">
<p align="center"> Fig. 2 Example PATH Environment Variable Setup on Windows</p>
</p>

## Repository Setup
1. Clone this repository to your local machine using the following command:

```bash
git clone https://github.com/vikiru/CodeSmell.git
```

2. Move to the root directory of the repository and run the following command to install the required dependencies (this will additionally run the tests that are created within the repo, which will begin invoking Joern - may take some time on older hardware):

```bash
mvn install
```

However, Joern invocation can be skipped using this variation of the above command:

```bash
mvn -Dskip=true install 
```

3. Install any missing Python dependencies by using the following command:

```bash
pip install -U -r requirements.txt
```

### Clone Repository and Install Maven Dependencies

![Setup](https://user-images.githubusercontent.com/72267229/232152651-2524e412-cd7a-451e-a56a-3b6d1ed4c82e.gif)

### Install Required Python Packages

![PythonSetup](https://user-images.githubusercontent.com/72267229/232144741-6c4fc624-ed1c-4aab-a5a3-b8211dc35732.gif)
