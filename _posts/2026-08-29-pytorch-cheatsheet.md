---
title: PyTorch cheatsheet
date: 2026-08-29
tags: [pytorch, deep learning, reference]
excerpt: Tensors, autograd, the layer catalogue, the training loop written out in full, DataLoader, mixed precision, quantisation, ONNX export, TorchScript and the profiling and debugging tools — one page to scroll and copy from.
draft: false
---

The companion to the [TensorFlow cheatsheet](post.html?p=tensorflow-cheatsheet):
the same ground in PyTorch, where the training loop is yours to write and the
graph is built as it runs.

Tensors and autograd, the module catalogue, the loop in full, input pipelines,
GPU and mixed precision, then the deployment end — quantisation, ONNX,
TorchScript — and the tools for working out why it is slow.

```{note} Where this comes from
Adapted from [Eya Garci's PyTorch cheatsheet](https://eyagarci.github.io/posts/PyTorch-Cheatsheet/),
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
structure and the code selection are hers; the prose is rewritten and several
sections are extended.
```

## Installation

```bash
# CPU
pip install torch torchvision torchaudio

# CUDA 12.1
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# check
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

## Tensors

A tensor is an n-dimensional array with a dtype, a device, and — unlike NumPy —
a `requires_grad` flag that decides whether operations on it are recorded.

### Creating them

```python
import torch

torch.tensor([1, 2, 3, 4])                    # from a list
torch.from_numpy(np_array)                    # shares memory with NumPy

torch.zeros(3, 4)
torch.ones(2, 3)
torch.empty(2, 3)                             # uninitialised — whatever was there
torch.full((2, 3), 7)

torch.randn(3, 3)                             # standard normal
torch.rand(2, 2)                              # uniform [0, 1)
torch.randint(0, 10, (2, 2))

torch.arange(0, 10, 2)                        # 0, 2, 4, 6, 8
torch.linspace(0, 1, steps=5)
torch.eye(3)

torch.zeros_like(x)                           # match shape, dtype and device
```

`torch.from_numpy` shares the underlying buffer, so writing to the NumPy array
changes the tensor. `torch.tensor(np_array)` copies.

### Inspecting them

```python
x = torch.randn(2, 3)

x.shape         # torch.Size([2, 3])
x.dtype         # torch.float32
x.device        # cpu
x.ndim          # 2
x.numel()       # 6
x.requires_grad # False
```

### Changing dtype and device

```python
x.float()                    # to float32
x.long()                     # to int64
x.to(torch.float16)

x.to("cuda")                 # or .cuda()
x.cpu().numpy()              # back to NumPy — must be on CPU and detached
```

## Tensor operations

### Arithmetic

```python
a + b        # or torch.add(a, b)
a - b
a * b        # element-wise
a / b
a ** 2

a.add_(b)    # trailing underscore = in place, modifies a
```

In-place operations save memory and are the usual cause of "a variable needed
for gradient computation has been modified" — autograd needs the original
value.

### Matrix products

```python
A @ B                    # or torch.matmul(A, B)
A.T                      # transpose, 2-D only
A.transpose(0, 1)        # swap two named dimensions
torch.bmm(A, B)          # batched matrix multiply
torch.einsum("bij,bjk->bik", A, B)
```

### Reductions

```python
x.sum()
x.sum(dim=0)              # collapse rows
x.mean(dim=1, keepdim=True)
x.max()
x.max(dim=1)              # returns (values, indices)
x.argmax(dim=1)
x.std(), x.var()
```

`keepdim=True` keeps the reduced axis with length 1, which is what makes the
result broadcast back against the original.

### Reshaping

```python
x.view(4, 2)              # needs contiguous memory, shares storage
x.reshape(4, 2)           # copies if it has to
x.flatten()
x.unsqueeze(0)            # (2, 3) -> (1, 2, 3)
x.squeeze()               # drop every axis of size 1
x.permute(2, 0, 1)        # reorder axes
x.contiguous()            # force a contiguous copy
```

`view` fails after a `transpose` or `permute` because the memory is no longer
laid out in order — `reshape`, or an explicit `.contiguous()`, is the fix.

### Indexing

```python
x[0]
x[:, 0]
x[0:2, 1:3]
x[x > 0]                                # boolean mask, returns 1-D
torch.masked_select(x, mask)
torch.index_select(x, dim=0, index=torch.tensor([0, 2]))
torch.gather(x, 1, indices)
```

### Joining and splitting

```python
torch.cat([a, b], dim=0)      # along an existing axis
torch.stack([a, b], dim=0)    # creates a new axis

torch.chunk(x, 2, dim=0)      # into 2 pieces
torch.split(x, 2, dim=0)      # pieces of size 2
```

## Autograd

Every operation on a tensor with `requires_grad=True` is recorded; `backward()`
replays the recording.

```python
x = torch.tensor(3.0, requires_grad=True)

y = x ** 2
y.backward()
x.grad            # tensor(6.)
```

For non-scalar outputs you have to say which direction to differentiate:

```python
y = x ** 2
y.backward(torch.ones_like(y))
```

```{warning} Gradients accumulate
`.grad` is added to, not overwritten. That is deliberate — it is how gradient
accumulation works — but it means `optimizer.zero_grad()` at the top of every
training step is mandatory, not tidiness.
```

### Turning it off

```python
with torch.no_grad():
    predictions = model(x)          # no graph, less memory

y = x.detach()                      # a tensor sharing data, outside the graph

@torch.inference_mode()             # stronger than no_grad; use for serving
def predict(x):
    return model(x)
```

## Building a model

Everything is an `nn.Module` with a `forward`:

```python
import torch.nn as nn
import torch.nn.functional as F


class Net(nn.Module):
    def __init__(self, in_dim=784, hidden=128, out_dim=10):
        super().__init__()
        self.fc1 = nn.Linear(in_dim, hidden)
        self.dropout = nn.Dropout(0.2)
        self.fc2 = nn.Linear(hidden, out_dim)

    def forward(self, x):
        x = F.relu(self.fc1(x))
        x = self.dropout(x)
        return self.fc2(x)


model = Net()
```

Note what is *not* there: no softmax on the output. `nn.CrossEntropyLoss`
applies log-softmax internally, so the model returns raw logits. Adding a
softmax as well is the single most common PyTorch bug.

### Sequential, ModuleList, ModuleDict

```python
model = nn.Sequential(
    nn.Linear(784, 128), nn.ReLU(),
    nn.Dropout(0.2),
    nn.Linear(128, 10),
)

self.layers = nn.ModuleList([nn.Linear(64, 64) for _ in range(4)])
self.heads = nn.ModuleDict({"cls": nn.Linear(64, 10), "reg": nn.Linear(64, 1)})
```

Use `ModuleList`, never a plain Python list: a list's contents are invisible to
`.parameters()`, so those layers silently never train.

### The layer catalogue

```python
# dense and convolutional
nn.Linear(in_features, out_features)
nn.Conv1d(in_channels, out_channels, kernel_size, stride=1, padding=0)
nn.Conv2d(3, 32, kernel_size=3, padding=1)
nn.ConvTranspose2d(32, 16, kernel_size=3, stride=2)

# pooling
nn.MaxPool2d(2, 2)
nn.AvgPool2d(2)
nn.AdaptiveAvgPool2d((1, 1))       # any input size to a fixed output

# normalisation
nn.BatchNorm1d(64)
nn.BatchNorm2d(32)
nn.LayerNorm(512)
nn.GroupNorm(8, 64)

# regularisation
nn.Dropout(0.5)
nn.Dropout2d(0.2)

# activations
nn.ReLU()
nn.LeakyReLU(0.01)
nn.GELU()
nn.SiLU()
nn.Sigmoid()
nn.Tanh()

# shaping
nn.Flatten()
nn.Embedding(num_embeddings=10000, embedding_dim=128)
```

`nn.AdaptiveAvgPool2d((1, 1))` is what lets a convolutional backbone accept any
input resolution — it is the standard bridge to a classification head.

### A convolutional model

```python
class CNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 32, 3, padding=1), nn.BatchNorm2d(32), nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(32, 64, 3, padding=1), nn.BatchNorm2d(64), nn.ReLU(),
            nn.MaxPool2d(2),
        )
        self.pool = nn.AdaptiveAvgPool2d((1, 1))
        self.classifier = nn.Linear(64, num_classes)

    def forward(self, x):
        x = self.features(x)
        x = self.pool(x).flatten(1)
        return self.classifier(x)
```

Note `bias=False` is worth adding to a `Conv2d` immediately followed by
`BatchNorm2d` — the normalisation's shift parameter makes the bias redundant.

### A residual block

```python
class ResidualBlock(nn.Module):
    def __init__(self, channels):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1, bias=False)
        self.bn1 = nn.BatchNorm2d(channels)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1, bias=False)
        self.bn2 = nn.BatchNorm2d(channels)

    def forward(self, x):
        identity = x
        out = F.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        return F.relu(out + identity)
```

## Recurrent layers

```python
nn.RNN(input_size, hidden_size, num_layers, batch_first=True)
nn.LSTM(input_size=64, hidden_size=128, num_layers=2, batch_first=True)
nn.GRU(input_size=64, hidden_size=128, batch_first=True)
nn.LSTM(64, 128, bidirectional=True, batch_first=True)
```

```{warning} batch_first
The default is `False`, meaning `(seq_len, batch, features)`. Almost every
other part of PyTorch puts batch first. Pass `batch_first=True` and be
consistent, or spend an afternoon debugging a transpose.
```

A complete sequence classifier:

```python
class LSTMClassifier(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, num_classes):
        super().__init__()
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers,
                            batch_first=True, dropout=0.2)
        self.fc = nn.Linear(hidden_size, num_classes)

    def forward(self, x):
        out, (h_n, c_n) = self.lstm(x)
        return self.fc(out[:, -1, :])          # the last timestep
```

`out` holds every timestep's hidden state; `h_n` holds only the last, per
layer. For a bidirectional model, `out[:, -1, :]` is the wrong thing to take —
the backward direction's useful state is at position 0.

## Transformers

```python
encoder_layer = nn.TransformerEncoderLayer(
    d_model=512, nhead=8, dim_feedforward=2048,
    dropout=0.1, batch_first=True, norm_first=True,
)
encoder = nn.TransformerEncoder(encoder_layer, num_layers=6)

attn = nn.MultiheadAttention(embed_dim=512, num_heads=8, batch_first=True)
output, weights = attn(query, key, value, key_padding_mask=mask)
```

`norm_first=True` is pre-norm, which trains far more reliably at depth than the
post-norm arrangement of the original paper. A causal mask for a decoder:

```python
mask = nn.Transformer.generate_square_subsequent_mask(seq_len)
```

## The training loop

Nothing is hidden here, which is the point:

```python
model = Net().to(device)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=epochs)

for epoch in range(epochs):
    model.train()
    running_loss = 0.0

    for inputs, targets in train_loader:
        inputs, targets = inputs.to(device), targets.to(device)

        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, targets)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()

        running_loss += loss.item() * inputs.size(0)

    scheduler.step()

    model.eval()
    correct = total = 0
    with torch.no_grad():
        for inputs, targets in val_loader:
            inputs, targets = inputs.to(device), targets.to(device)
            predicted = model(inputs).argmax(dim=1)
            correct += (predicted == targets).sum().item()
            total += targets.size(0)

    print(f"epoch {epoch + 1}  loss {running_loss / len(train_loader.dataset):.4f}"
          f"  val acc {correct / total:.4f}")
```

Three things that are easy to get wrong: `model.train()` and `model.eval()`
switch dropout and batch-norm behaviour and must both be called every epoch;
`loss.item()` detaches the value, and accumulating `loss` itself instead keeps
the whole graph alive until you run out of memory; and validation belongs
inside `torch.no_grad()`.

### Losses

```python
nn.CrossEntropyLoss()                 # multi-class — takes logits, integer targets
nn.BCEWithLogitsLoss()                # binary — takes logits, prefer over BCELoss
nn.NLLLoss()                          # if you already applied log_softmax
nn.MSELoss()
nn.L1Loss()
nn.SmoothL1Loss()                     # Huber
nn.KLDivLoss(reduction="batchmean")
```

`BCEWithLogitsLoss` fuses the sigmoid into the loss with a numerically stable
formulation. `BCELoss` on a sigmoid output is the same maths and worse
conditioned.

### Optimisers and schedules

```python
torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9, nesterov=True)
torch.optim.Adam(model.parameters(), lr=1e-3, betas=(0.9, 0.999))
torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)
torch.optim.RMSprop(model.parameters(), lr=1e-3)
```

```python
lr_scheduler.StepLR(optimizer, step_size=30, gamma=0.1)
lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)
lr_scheduler.ReduceLROnPlateau(optimizer, mode="min", factor=0.5, patience=5)
lr_scheduler.OneCycleLR(optimizer, max_lr=0.01, total_steps=1000)
```

Prefer `AdamW` to `Adam` with `weight_decay`: in Adam the decay is folded into
the gradient and then scaled by the adaptive term, which is not weight decay at
all. AdamW decouples it. `ReduceLROnPlateau` is the one scheduler that takes an
argument — `scheduler.step(val_loss)`.

## Data

```python
from torch.utils.data import Dataset, DataLoader


class MyDataset(Dataset):
    def __init__(self, data, targets, transform=None):
        self.data = data
        self.targets = targets
        self.transform = transform

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        sample = self.data[idx]
        if self.transform:
            sample = self.transform(sample)
        return sample, self.targets[idx]


loader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,
    num_workers=4,
    pin_memory=True,
    drop_last=True,
    persistent_workers=True,
)
```

`num_workers` moves loading off the main process, `pin_memory` makes the
host-to-device copy faster, and `persistent_workers` stops them being torn down
and recreated every epoch. On Windows, worker processes re-import the main
module, so the training entry point must sit behind
`if __name__ == "__main__":`.

### Augmentation

```python
from torchvision import transforms

train_transform = transforms.Compose([
    transforms.RandomResizedCrop(224),
    transforms.RandomHorizontalFlip(),
    transforms.ColorJitter(0.4, 0.4, 0.4),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225]),
])

val_transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225]),
])
```

Those normalisation constants are ImageNet's, and a pretrained backbone expects
exactly them. Augmentation goes on the training transform only — augmenting the
validation set makes the metric noisy and optimistic.

## GPU

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model = model.to(device)
inputs = inputs.to(device, non_blocking=True)

torch.cuda.device_count()
torch.cuda.get_device_name(0)
torch.cuda.memory_allocated() / 1e9
torch.cuda.empty_cache()
```

Both the model and the data must be on the same device; the error message when
they are not is at least explicit about it.

### Mixed precision

```python
from torch.amp import autocast, GradScaler

scaler = GradScaler("cuda")

for inputs, targets in train_loader:
    optimizer.zero_grad()

    with autocast("cuda", dtype=torch.float16):
        outputs = model(inputs)
        loss = criterion(outputs, targets)

    scaler.scale(loss).backward()
    scaler.unscale_(optimizer)                       # before clipping
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    scaler.step(optimizer)
    scaler.update()
```

The `GradScaler` exists because float16 gradients underflow to zero: it
multiplies the loss up before the backward pass and divides back out
afterwards. With `bfloat16` on hardware that supports it the scaler is
unnecessary — the exponent range is the same as float32.

## Transfer learning

```python
from torchvision import models

model = models.resnet50(weights=models.ResNet50_Weights.IMAGENET1K_V2)

for param in model.parameters():
    param.requires_grad = False                  # freeze everything

model.fc = nn.Linear(model.fc.in_features, num_classes)   # new head, trainable

optimizer = torch.optim.AdamW(
    [p for p in model.parameters() if p.requires_grad], lr=1e-3
)
```

Replacing `model.fc` after freezing works because the new layer is created with
`requires_grad=True`. To fine-tune deeper later, unfreeze the last block and
drop the learning rate by an order of magnitude — a full-size learning rate on
pretrained weights destroys them in the first few steps.

Available backbones:

```python
models.resnet18(weights="DEFAULT")
models.resnet50(weights="DEFAULT")
models.efficientnet_b0(weights="DEFAULT")
models.mobilenet_v3_small(weights="DEFAULT")
models.vit_b_16(weights="DEFAULT")
models.convnext_tiny(weights="DEFAULT")
```

## Audio

```python
import torchaudio
import torchaudio.transforms as T

waveform, sample_rate = torchaudio.load("audio.wav")

resampler = T.Resample(orig_freq=sample_rate, new_freq=16000)
waveform = resampler(waveform)

spec = T.Spectrogram(n_fft=1024, hop_length=512)(waveform)

mel = T.MelSpectrogram(
    sample_rate=16000, n_fft=1024, hop_length=512, n_mels=128,
)(waveform)

mfcc = T.MFCC(
    sample_rate=16000, n_mfcc=40,
    melkwargs={"n_fft": 400, "hop_length": 160, "n_mels": 23},
)(waveform)
```

These are `nn.Module`s, so they run on the GPU and inside a model. Computing
the mel spectrogram on device as the first layer, rather than in the
DataLoader, is often the single biggest speedup in an audio pipeline — and it
keeps the feature extraction inside the exported graph, where it belongs.

`SpecAugment`-style masking for augmentation:

```python
spec = T.FrequencyMasking(freq_mask_param=15)(spec)
spec = T.TimeMasking(time_mask_param=35)(spec)
```

## Distributed training

```python
# simple, and slower than it looks
model = nn.DataParallel(model)
```

`DataParallel` replicates the model every forward pass and bottlenecks on one
GPU. Prefer `DistributedDataParallel`, one process per GPU:

```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data.distributed import DistributedSampler

dist.init_process_group(backend="nccl")
torch.cuda.set_device(local_rank)

model = DDP(model.to(local_rank), device_ids=[local_rank])

sampler = DistributedSampler(dataset)
loader = DataLoader(dataset, batch_size=32, sampler=sampler)

for epoch in range(epochs):
    sampler.set_epoch(epoch)          # without this every epoch shuffles alike
    ...
```

```bash
torchrun --nproc_per_node=4 train.py
```

## Quantisation

Weights and activations from float32 to int8: roughly a quarter of the size,
two to four times faster inference, and a small accuracy cost.

```python
# dynamic — the easy one, weights quantised, activations at runtime
model_quantized = torch.quantization.quantize_dynamic(
    model, {nn.Linear, nn.LSTM}, dtype=torch.qint8
)

# static — better accuracy, needs calibration data
model.eval()
model.qconfig = torch.quantization.get_default_qconfig("fbgemm")
model_prepared = torch.quantization.prepare(model)

with torch.no_grad():
    for data, _ in calibration_loader:
        model_prepared(data)          # observe the activation ranges

model_quantized = torch.quantization.convert(model_prepared)
```

Quantisation-aware training simulates the rounding during training, so the
weights adapt to it:

```python
model.train()
model.qconfig = torch.quantization.get_default_qat_qconfig("fbgemm")
model_prepared = torch.quantization.prepare_qat(model)

# ... train as normal ...

model_prepared.eval()
model_quantized = torch.quantization.convert(model_prepared)
```

Dynamic quantisation suits models dominated by linear and recurrent layers.
Convolutional networks need static quantisation or QAT to see the benefit,
because their activations are where the time goes.

## Export

### ONNX

```python
dummy_input = torch.randn(1, 3, 224, 224)

torch.onnx.export(
    model, dummy_input, "model.onnx",
    input_names=["input"], output_names=["output"],
    dynamic_axes={"input": {0: "batch"}, "output": {0: "batch"}},
    opset_version=17,
)
```

```python
import onnxruntime as ort

session = ort.InferenceSession("model.onnx")
outputs = session.run(None, {"input": input_array})
```

`dynamic_axes` is what stops the exported graph being frozen to batch size 1.
Export from `model.eval()`, or dropout and batch-norm are baked in with their
training behaviour.

### TorchScript

```python
# tracing: runs the model once and records the operations
traced = torch.jit.trace(model, dummy_input)
traced.save("model_traced.pt")

# scripting: compiles the Python, control flow included
scripted = torch.jit.script(model)
scripted.save("model_scripted.pt")

loaded = torch.jit.load("model_traced.pt")
```

Tracing is easier and silently wrong for any model whose forward pass branches
on the data — the trace records the path taken by that one input. Script those.

## Saving and loading

```python
# weights only — the portable option
torch.save(model.state_dict(), "model.pth")
model.load_state_dict(torch.load("model.pth", weights_only=True))

# a full checkpoint
torch.save({
    "epoch": epoch,
    "model_state_dict": model.state_dict(),
    "optimizer_state_dict": optimizer.state_dict(),
    "scheduler_state_dict": scheduler.state_dict(),
    "loss": loss,
}, "checkpoint.pth")

checkpoint = torch.load("checkpoint.pth", weights_only=True)
model.load_state_dict(checkpoint["model_state_dict"])
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])
```

Save the `state_dict`, not the model object — pickling the object ties the file
to your module layout, and it breaks the moment a class moves. Resuming
training needs the optimizer state too: Adam's moment estimates are not
recoverable from the weights.

## Debugging and profiling

```python
print(model)                                        # the module tree
sum(p.numel() for p in model.parameters())          # parameter count

for name, param in model.named_parameters():
    if param.grad is not None:
        print(name, param.grad.norm().item())       # watch for 0 or nan

torch.autograd.set_detect_anomaly(True)             # slow; finds the nan's origin
```

Hooks let you look at intermediate activations without touching the model:

```python
activations = {}


def hook(name):
    def fn(module, inputs, output):
        activations[name] = output.detach()
    return fn


handle = model.layer3.register_forward_hook(hook("layer3"))
_ = model(x)
handle.remove()                                     # always remove it
```

The profiler:

```python
from torch.profiler import profile, record_function, ProfilerActivity

with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
             record_shapes=True, profile_memory=True) as prof:
    with record_function("model_inference"):
        model(inputs)

print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=10))
```

Time the first few iterations separately — CUDA kernel autotuning and memory
allocation make them unrepresentative, and a profile that includes them mostly
measures warm-up.

## Techniques worth having

**Gradient accumulation** — a large effective batch on a small GPU:

```python
accumulation_steps = 4

for i, (inputs, targets) in enumerate(train_loader):
    loss = criterion(model(inputs), targets) / accumulation_steps
    loss.backward()

    if (i + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()
```

The division matters: without it the effective learning rate is four times
what you think.

**Gradient clipping** — the standard guard for recurrent models:

```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

**Early stopping**, tracking the best state rather than the last:

```python
best_loss, patience, wait = float("inf"), 10, 0

if val_loss < best_loss:
    best_loss, wait = val_loss, 0
    best_state = {k: v.clone() for k, v in model.state_dict().items()}
else:
    wait += 1
    if wait >= patience:
        model.load_state_dict(best_state)
        break
```

**Label smoothing**, against overconfidence:

```python
criterion = nn.CrossEntropyLoss(label_smoothing=0.1)
```

**Focal loss**, for heavy class imbalance:

```python
class FocalLoss(nn.Module):
    def __init__(self, alpha=0.25, gamma=2.0):
        super().__init__()
        self.alpha, self.gamma = alpha, gamma

    def forward(self, logits, targets):
        ce = F.cross_entropy(logits, targets, reduction="none")
        pt = torch.exp(-ce)
        return (self.alpha * (1 - pt) ** self.gamma * ce).mean()
```

**Stochastic weight averaging**, for a flatter minimum at almost no cost:

```python
from torch.optim.swa_utils import AveragedModel, SWALR, update_bn

swa_model = AveragedModel(model)
swa_scheduler = SWALR(optimizer, swa_lr=0.05)

# in the last quarter of training
swa_model.update_parameters(model)
swa_scheduler.step()

update_bn(train_loader, swa_model)     # batch-norm statistics for the average
```

The `update_bn` call is not optional — the averaged weights have never seen
data, so their batch-norm running statistics are stale.

**Test-time augmentation**, when accuracy matters more than latency:

```python
model.eval()
with torch.no_grad():
    preds = model(x).softmax(1) + model(torch.flip(x, dims=[3])).softmax(1)
    preds /= 2
```

## Things worth doing by default

- Logits from the model, softmax inside the loss — never both.
- `model.train()` and `model.eval()` around every phase.
- `optimizer.zero_grad()` first, every step.
- `torch.no_grad()` or `inference_mode()` for anything that is not training.
- `num_workers > 0` and `pin_memory=True` on the DataLoader; the input pipeline
  is the bottleneck more often than the model.
- Mixed precision on any modern GPU — `bfloat16` where it is supported, and
  then the `GradScaler` can go.
- Save the `state_dict`, and save the optimizer with it if you might resume.
- Seed everything before comparing anything:

```python
torch.manual_seed(42)
np.random.seed(42)
torch.backends.cudnn.deterministic = True
torch.backends.cudnn.benchmark = False
```

The last two trade speed for reproducibility. Leave `benchmark = True` while
developing — it lets cuDNN pick the fastest algorithm for your fixed input
shape — and turn it off when you need a run you can repeat exactly.
