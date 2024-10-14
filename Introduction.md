# Introduction

In this tutorial, we will guide you step by step through the process of writing experiment specifications using our custom **Domain-Specific Language (DSL)**. You will also learn how to run these specifications on the **Experimentation Engine**. The tutorial is designed to provide you with a comprehensive understanding of how to define experiments using the DSL and leverage the Experimentation Engine to execute them efficiently.

By the end of this tutorial, you will be able to:
- Write clear and effective experiment specifications.
- Understand key elements and syntax of the DSL.
- Run and monitor experiments on the Experimentation Engine.

Let's get started!

# Getting Started with ExpEngine

To get started with the **Experimentation Engine (ExpEngine)**, follow the steps below to set up your environment and begin writing your experiment specifications.

## Step 1: Clone the ExpEngine Repository

First, you need to clone the ExpEngine repository to your local machine. Open your terminal and run the following command:

```bash
git clone https://github.com/KeerthigaRajenthiram/ExpEngine-Manual.git
```


## Step 2: Set Up Your Development Environment

### Use an IDE

To effectively manage your project files and run or debug your code, we recommend using an Integrated Development Environment (IDE). Choose your preferred IDE to get started.

To configure and prepare **ExpEngine**, follow these steps:

1. **Install Python:**
   - Ensure Python is installed on your system. verify that Python is correctly installed by checking the version:
     ```bash
     python --version  # or python3 --version 
     ```

2. **Create a virtual environment:**
   - Set up a Python virtual environment for the ExpEngine to manage dependencies.
     ```bash
     python -m venv env
     source env/bin/activate  # On Windows use `env\Scripts\activate`
     ```

3. **Install textx:**
   - Install the textx library for DSL parsing.
     ```bash
     pip install textx
     ```

4. **Install matplotlib:**
   - Install matplotlib for generating plots (optional but recommended).
     ```bash
     pip install matplotlib
     ```

5. **Install proactive:**
   - Install proactive for experiment execution.
     ```bash
     pip install proactive
     ```

6. **Change the proactive credentials in credentials.py:**
   - Update the `credentials.py` file with necessary credentials for proactive usage.


## Step 4: Running ExpEngine

To run **ExpEngine**, follow these steps:

1. **Activate the Virtual Environment**
   - If you haven't done so already, activate your virtual environment. Use the following command based on your operating system:

   - **On macOS and Linux:**
     ```bash
     source venv/bin/activate
     ```

   - **On Windows:**
     ```bash
     .\env\Scripts\activate
     ```

2. **Navigate to the Project Directory**
   - Change your directory to the `exp-engine` folder where the main script is located:
     ```bash
     cd exp-engine
     ```

3. **Run the ExpEngine Script**
   - Execute the main script to start the ExpEngine:
     ```bash
     python exp_engine.py
     ```

## Step 5: Verify the Output

Ensure that the **ExpEngine** is functioning correctly and producing the desired results as below.

//add a screenshot 

aa


