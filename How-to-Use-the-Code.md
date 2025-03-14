The source code is available at https://github.com/ebiga/gpr_aniso_trials.
It runs successfully with Pyton 3.12, but not with 3.13. I wouldn't try with anything less than 3.9.

The setup for the run is done via the ''casesetup.hjson'' file. This is a human-readable json format, so no need to go crazy with json rules there.

You can pick the case size and the method to fit.

The code can optimise the hyperparameters and will save the model in an adequate file format.
Flag ''if_train_optim'' controls if you want to do that (True). If set to False, it will try to load the saved model.
At the moment the casesetup file does not allow for direct definition of hyperparameters.

Further down the file you have the specific options for each of the available models.