In this section, we will guide you through an example of working with parametric variants. A task can have different parameters, and each parameter can have different potential values. This allows for more flexible experimentation by exploring different combinations of parameter values within a task.


## Step 1: Create a New File
 Create a new file called `parametric_variant_experiment.xxp` by clicking on the "New File" icon as shown in the image below.

 ![](image-placeholder)

## Step 2: Defining Task Variants

In this example, the task `TrainModel` has two parameters: `epochs` and `batch_size`, each of which can take on different values. We define parametric variants of the `TrainModel` task by specifying these parameters with their potential values as below.

```
space S1 of TrainModel_NN {
    strategy gridsearch;
    param epochs_vp = range(60,100,20);
    param batch_size_vp = enum(64,128);

    configure task TrainModel {
         param epochs = epochs_vp;
         param batch_size = batch_size_vp;
    }
}

space S2 of TrainModel_RNN {
    strategy gridsearch;
    param epochs_vp = range(150,200,5);
    param batch_size_vp = enum(32, 64, 128);

    configure task TrainModel {
         param epochs = epochs_vp;
         param batch_size = batch_size_vp;
    }
}
```
> **Note:** We refer to these different task variants as *fully determined workflows*. Each variant represents a distinct, fully defined workflow configuration based on the specific task implementation.

 
## Step 3: Full Code Example
Below is the full code for a parametric variant experiment. You can copy and paste this code into the `parametric_variant_experiment.xxp` file to get started:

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
    strategy gridsearch;
    param epochs_vp = range(60,100,20);
    param batch_size_vp = enum(64,128);

    configure task TrainModel {
         param epochs = epochs_vp;
         param batch_size = batch_size_vp;
    }
  }

  space S2 of TrainModel_RNN {
    strategy gridsearch;
    param epochs_vp = range(150,200,5);
    param batch_size_vp = enum(32, 64, 128);

    configure task TrainModel {
         param epochs = epochs_vp;
         param batch_size = batch_size_vp;
    }
  }
}
```