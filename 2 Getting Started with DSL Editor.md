To start working with the DSL editor for writing your experiment specifications, follow these instructions:

## Step 1: Access the DSL Editor
   - Open the following URL in your browser:
     [DSL Editor](https://ide.expvis.smartarch.cz/?folder=/home/user/workspace/)
   - You will need to use the following password to log in:
     ```
     xxx
     ```
## Step 2: Create a New File
 Create a new file called `example1` by clicking on the "New File" icon as shown in the image below.


 
## Step 3: Understanding the Syntax

Here’s a breakdown of the key elements of the DSL syntax:

### 1. **Package**
   The `package` keyword defines the package name of your workflow. Every experiment specification starts with a package declaration.

```
   package Example;
```

### 2. **Workflow**
The workflow defines the main workflow for the experiment.
```
   workflow main_workflow {}
```
### 3. **Workflow Tasks**
  Define the tasks that are part of the workflow.
```
   define task Task1;
```

### 4. **Task Connections**
  Define how tasks are connected to one another.
```
   START -> Task1 -> Task2 -> END;
```

### 5. **Task Configuration**
 Define the configuration settings for individual tasks, such as implementation and dependencies.
```
   configure task Task1 {
    implementation "task-library.Task1";
    dependency "tasks/src/**";
  }
```
### 6. **Input/Output Data**
Specify the input and output data for tasks.
```
  define input data ExampleInput;
  define output data ExampleOutput;
```

### 7. **Input/Output Data**
Specify the input and output data for tasks.
```
  configure data ExampleInput {
    path "datasets/example-input/**";
  }
```

### 8. **Data Connections**
  Define how data are connected to the tasks.
```
  InputData --> Task1.InputData;
  Task2.OutputData --> OutputData;
```

### 9. **Experiment Specification**
The experiment block defines the control for your experiment interms of spaces and events.
```
  experiment EXP {
    control {
        S1 -> E1;
    }

    space S1 of main_workflow {
        strategy singlerun;
    }
     
    event E1 {
        type automated;
        task check(average, "accuracy", ">80", S1);
    }
    
}
```

> **Note:**  
>- The strategy of an experiment space could involve a **single run**, **random search**, or **grid search** to explore different configurations.
> - The events within the experiment can be either **automated** or **manual**, depending on the desired level of control and user interaction.
>
> We will explore examples of each strategy and event type in detail later in this guide.
