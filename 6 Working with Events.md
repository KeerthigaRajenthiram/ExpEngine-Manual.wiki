The control logic of an experiment can include spaces and events. Events allow for dynamic decision-making within the workflow. They can either be manual, requiring human intervention, or automated, triggered by specific conditions in the workflow.


## Step 1: Create a New File
 Create a new file called `events_experiment.xxp` by clicking on the "New File" icon as shown in the image below.

 ![](image-placeholder)

## Step 2: Defining Events

### Automated Events
Automated events are triggered automatically based on conditions set within the workflow. For instance, an event could be triggered when a task produces an output that meets certain criteria.

```
event E1 {
        type automated;
        task check(average, "accuracy", ">80", S1);
}
```
### Manual Events

Manual events require user interaction to continue the workflow. For example, you can define a manual event to wait for confirmation or input before proceeding to the next space in the workflow.

```
event E2 {
        type manual;
        task review_and_modify(average, "accuracy" , S3 , S4);
}
```


 
## Step 3: Full Code Example
Below is the full code for an experiment with events. You can copy and paste this code into the `events_experiment.xxp` file to get started:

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
                S1 -> E1;
                E1 ?-> S2 {condition "True"};
                E1 ?-> S3 {condition "False"};
                S2 -> E2;
                S3 -> E2;
                E2 -> S4;
    }

    event E1 {
        type automated;
        task check(average, "accuracy", ">80", S1);
    }
    
    event E2 {
        type manual;
        task review_and_modify(average, "accuracy" , S3 , S4);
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

    space S2 of TrainModel_NN {
        strategy gridsearch;
        param epochs_vp = range(150,200,5);
        param batch_size_vp = enum(32, 64, 128);
    
        configure task TrainModel {
             param epochs = epochs_vp;
             param batch_size = batch_size_vp;
        }
    }

    space S3 of TrainModel_RNN {
        strategy gridsearch;
        param epochs_vp = range(60,100,20);
        param batch_size_vp = enum(64, 128);
    
        configure task TrainModel {
             param epochs = epochs_vp;
             param batch_size = batch_size_vp;
        }
    }
    
    space S4 of TrainModel_RNN {
        strategy randomsearch;
        param epochs_vp = range(150,200,5);
        param batch_size_vp = enum(32, 64, 128);
        runs = 5;
    
        configure task TrainModel {
             param epochs = epochs_vp;
             param batch_size = batch_size_vp;
        }
    }
}

```