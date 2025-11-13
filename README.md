Torch-MLIR Example
Student: Kha Nguyen
For this assignment, I created the directory “torchmlir_example” and placed the provided files (torchmlir_example.py, tensor_generate_example.mlir, and the handout). I attempted to install torch-mlir on macOS with Python 3.11, but pip reported:
ERROR: No matching distribution found for torch-mlir
Because of this, I could not run torch-mlir-opt locally. The assignment instructions say that if torch-mlir is not installed, I may follow the instructor’s demo instead. I followed the demo and learned the lowering pipeline conceptually.
Lowering Pipeline (from the demo):
PyTorch to Torch MLIR
The file torchmlir_example.py defines a simple PyTorch model that computes x @ x.T + 1.0 and applies ReLU. In the demo, running the script generates model.torch.mlir, which contains high-level Torch dialect operations that represent the model.
Torch MLIR to Linalg-on-Tensors MLIR
Using the backend lowering pipeline in torch-mlir-opt, Torch dialect operations are converted into linalg-on-tensors operations. The output file is model.linalg.mlir. This version expresses the computation using generic tensor operations.
Linalg MLIR to LLVM Dialect MLIR
The demo next runs several mlir-opt passes (one-shot bufferize, convert-linalg-to-loops, lower-affine, convert-scf-to-cf, convert-to-llvm, and reconcile-unrealized-casts). This produces model.llvm.mlir, where the program is represented in the LLVM dialect.
LLVM Dialect MLIR to LLVM IR
Finally, mlir-translate is used to convert the LLVM dialect MLIR into standard LLVM IR inside model.ll. This IR can be compiled by regular LLVM tools.
Summary:
Even though torch-mlir could not be installed on my system, I followed the instructor’s demo as allowed by the assignment. I learned how a PyTorch model is lowered step-by-step through Torch MLIR, Linalg-on-Tensors MLIR, LLVM dialect MLIR, and finally into standard LLVM IR.
