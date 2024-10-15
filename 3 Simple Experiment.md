
In this section, we will guide you through a simple example of creating and running an experiment using ExpEngine.

## Step 1: Create a New Directory
 Create a new file called `simple_experiment` by clicking on the "New File" icon as shown in the image below.

 ![](image-placeholder)
 
## Step 2: Full Code Example
Below is the full code for a simple experiment. You can copy and paste this code into the DSL editor to get started:

```
package SimpleExperiment;

workflow simple_main {

  define task ReadData;
  define task Preprocessing;
  define task TrainModel;
  define task EvaluateModel;
  

START -> ReadData -> Preprocessing -> TrainModel -> EvaluateModel -> END;

  configure task Task1 {
    implementation "testcase_task_library.Testcase_task1";
  }

  cconfigure task ReadData {
    implementation "task_library.ReadData"; 
    dependency "tasks/ReadData/**";  
  }

  configure task Preprocessing {
    implementation "task_library.ReadData"; 
    dependency "tasks/Preprocessing/**";  
  }

  configure task TrainModel {
   implementation "task_library.ReadData"; 
    dependency "tasks/TrainModel/**";  
  }

  configure task EvaluateModel {
    implementation "task_library.ReadData"; 
    dependency "tasks/EvaluateModel/**";
  }

  define input data RawData;
  define output data SimpleOutput;


  RawData --> ReadData.RawData;
  EvaluateModel.SimpleOutput --> SimpleOutput;
  
 configure data RawData {
    path "data/input_data.csv"; 
  }
  
  configure data SimpleOutput {
    path "data/output_results.csv"; 
  }
}

experiment EXP {
  control {
     S1 -> E1;
  }
   
   space S1 of test_case_main {
       strategy singlerun;
   } 
   
   event E1 {
        type automated;
        task check(average, "accuracy", ">80", S1);
   }
}
```