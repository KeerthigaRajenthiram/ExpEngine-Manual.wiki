
In this section, we will guide you through an example of working with task variants. Task variants allow you to define multiple configurations or implementations of a task within your workflow. 


## Step 1: Create a New File
 Create a new file called `task_variant_experiment.xxp` by clicking on the "New File" icon as shown in the image below.

 ![](image-placeholder)

## Step 2: Defining Task Variants

In this example, the task `TrainModel` can be implemented in two different ways: using a Neural Network (NN) and a Recurrent Neural Network (RNN). We define these task variants as follows:
```
workflow TrainModel_NN from simple_main {
  configure task TrainModel {
      implementation "tasks/TrainModel/train_nn.py";
      dependency "tasks/TrainModel/**";  
  }
}

workflow TrainModel_RNN from simple_main {
  configure task TrainModel {
      implementation "tasks/TrainModel/train_rnn.py";
      dependency "tasks/TrainModel/**";  
  }
}
```
> **Note:** We refer to these different task variants as *fully determined workflows*. Each variant represents a distinct, fully defined workflow configuration based on the specific task implementation.

 
## Step 3: Full Code Example
Below is the full code for a task variant experiment. You can copy and paste this code into the `task_variant_experiment.xxp` file to get started:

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


workflow TrainModel_NN from simple_main {
  configure task TrainModel {
      implementation "tasks/TrainModel/train_nn.py";
      dependency "tasks/TrainModel/**";  
  }
}

workflow TrainModel_RNN from simple_main {
  configure task TrainModel {
      implementation "tasks/TrainModel/train_rnn.py";
      dependency "tasks/TrainModel/**";  
  }
}

experiment EXP {
  control {
     S1 -> S2;
  }
   
   space S1 of TrainModel_NN {
       strategy singlerun;
   } 
   
   space S2 of TrainModel_RNN {
       strategy singlerun;
   } 
}
```