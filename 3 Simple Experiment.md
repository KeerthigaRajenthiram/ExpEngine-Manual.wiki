
In this section, we will guide you through a simple example of creating and running an experiment using ExpEngine.

## Step 1: Create a New File
 Create a new file called `simple_experiment.xxp` by clicking on the "New File" icon as shown in the image below.

 ![](image-placeholder)
 
## Step 2: Full Code Example
Below is the full code for a simple experiment. You can copy and paste this code into the `simple_experiment.xxp` file to get started:

```
package SimpleExperiment;

workflow simple_main {

  define task ReadData;
  define task Preprocessing;
  define task TrainModel;
  define task EvaluateModel;
  

START -> ReadData -> Preprocessing -> TrainModel -> EvaluateModel -> END;

  cconfigure task ReadData {
    implementation "task_library.ReadData"; 
    dependency "tasks/ReadData/**";  
  }

  configure task Preprocessing {
    implementation "task_library.Preprocessing"; 
    dependency "tasks/Preprocessing/**";  
  }

  configure task TrainModel {
   implementation "task_library.TrainModel"; 
   dependency "tasks/TrainModel/**";  
  }

  configure task EvaluateModel {
    implementation "task_library.EvaluateModel"; 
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
     S1;
  }
   
   space S1 of simple_main {
       strategy singlerun;
   } 

}
```