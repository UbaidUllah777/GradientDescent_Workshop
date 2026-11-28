# Gradient Descent Workshop

**Course** · Foundations of Machine Learning

This workshop connects the gradient descent update rule to single-neuron regression and multilayer networks. The notebook follows the instructor's guided examples and implements the same training steps using PyTorch autograd, TensorFlow GradientTape and Keras.

## Team members

| Team member |
| --- |
| Ubaid Ullah |
| Ved Vishal Patel |
| Koushik Balne |
| Sukhchain Singh |

## Repository contents

- [GradientDescent_Workshop.ipynb](GradientDescent_Workshop.ipynb) contains the guided demonstrations, completed challenges, saved training outputs and 15 reflection answers.
- [requirements.txt](requirements.txt) pins the direct dependencies used for training and notebook execution.

## Run on Windows

Use Python 3.13.7. CPU execution is sufficient. If you already have the workshop environment, start at the activation command.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
```

Open the notebook in VS Code or your Jupyter frontend, select the Python interpreter in `.venv` as the kernel, and run all cells from the top. The examples use small synthetic datasets and fixed random seeds. Minor numerical differences can occur across platforms or libraries.

## Completed work and results

| Challenge | Initial MSE | Final MSE | Learned parameters or architecture |
| --- | ---: | ---: | --- |
| PyTorch manual update | 1.58013 | 8.98837e-13 | Weight 2.000000 |
| TensorFlow full batch | 5.23763 | 0.0154304 | Slope and intercept 2.103383, 0.696042 |
| TensorFlow noisy mini-batches | 5.25861 | 0.0695008 | Slope and intercept 2.003809, 0.970923 |
| Keras fit | 39.1205 | 0.00462629 | Weight and bias 2.056608, 0.833566 |
| Keras custom loop | 50.7685 | 0.000224909 | One hidden layer with eight ReLU units |

The TensorFlow extension uses fixed random noise, shuffled batches of two and full-dataset MSE measured after each epoch. It includes a loss plot and answers both extension questions. The noisy run changes both the targets and the update schedule, so the comparison cannot isolate their individual effects. The Keras challenges demonstrate both the high-level training workflow and the explicit forward, gradient and optimizer steps. The 15 reflections connect the mathematics to all three frameworks.

## Attribution and references

- [Original workshop by ProfEspinosaAIML](https://github.com/ProfEspinosaAIML/GradientDescent_Workshop)
- [PyTorch autograd tutorial](https://docs.pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html)
- [TensorFlow automatic differentiation guide](https://www.tensorflow.org/guide/autodiff)
- [Keras custom training loop guide](https://www.tensorflow.org/guide/keras/writing_a_training_loop_from_scratch)
- [Stanford CS231n optimization lecture](https://cs231n.stanford.edu/slides/2025/lecture_3.pdf)
- [Deep Learning by Goodfellow, Bengio and Courville](https://www.deeplearningbook.org/)
