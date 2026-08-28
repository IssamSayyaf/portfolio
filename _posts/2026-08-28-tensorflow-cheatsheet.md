---
title: TensorFlow cheatsheet
date: 2026-08-28
tags: [tensorflow, keras, deep learning, reference]
excerpt: One page for the TensorFlow and Keras calls that come up in practice — tensors, layers, the three model APIs, training loops, tf.data, mixed precision, TFLite export and profiling. Written to be scrolled and copied from, not read end to end.
draft: false
---

This is a reference page, not an article. It collects the TensorFlow and Keras
calls that actually come up when building and shipping a model: creating and
reshaping tensors, the layer catalogue, the three ways to define a model, the
training loop in both its short and long forms, input pipelines, GPU
configuration, export to TFLite, and profiling. Each block is meant to be copied
and adapted rather than read in order — use the Contents panel to jump.

```{note} Where this comes from
This page is adapted from [Eya Garci's TensorFlow cheatsheet](https://eyagarci.github.io/posts/TensorFlow-Cheatsheet/),
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
structure and much of the code selection are hers; the prose is rewritten and a
few sections are extended. Any errors introduced along the way are mine.
```

## Installation

```bash
# CPU
pip install tensorflow

# GPU (pulls the matching CUDA wheels)
pip install tensorflow[and-cuda]

# check
python -c "import tensorflow as tf; print(tf.__version__)"
```

## Imports

```python
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers, models
import numpy as np
```

## Tensors

A tensor is an n-dimensional array with a dtype and a device. It behaves like a
NumPy array, with two differences that matter: it can live on a GPU, and it is
immutable — every operation returns a new tensor rather than writing in place.
`tf.Variable` is the mutable exception, and it is what holds model weights.

### Creating them

```python
# from Python lists and NumPy
tf.constant([1, 2, 3, 4])
tf.constant(np.array([1, 2, 3, 4]))

# filled
tf.zeros((3, 4))
tf.ones((2, 3))

# random
tf.random.normal((3, 3), mean=0.0, stddev=1.0)
tf.random.uniform((2, 2), minval=0, maxval=10)

# ranges and identity
tf.range(start=0, limit=10, delta=2)
tf.eye(3)
```

### Inspecting them

```python
x = tf.constant([[1, 2], [3, 4]])

x.shape      # TensorShape([2, 2])
x.dtype      # tf.int32
x.ndim       # 2
tf.size(x)   # 4
```

### Changing dtype

```python
x = tf.constant([1.5, 2.7, 3.9])

tf.cast(x, dtype=tf.int32)   # truncates towards zero: [1, 2, 3]
x.numpy()                    # back to NumPy (eager only)
```

## Tensor operations

### Arithmetic and matrix products

```python
# element-wise
tf.add(a, b)          # a + b
tf.subtract(a, b)     # a - b
tf.multiply(a, b)     # a * b, element-wise — not a matrix product
tf.divide(a, b)       # a / b
tf.pow(a, 2)          # a ** 2

# matrix
x = tf.constant([[1, 2], [3, 4]])
y = tf.constant([[5, 6], [7, 8]])

tf.matmul(x, y)       # x @ y
tf.transpose(x)
```

The distinction between `tf.multiply` and `tf.matmul` is the one people trip
over: `*` is always element-wise, `@` is the matrix product.

### Reductions

```python
x = tf.constant([[1, 2, 3], [4, 5, 6]])

tf.reduce_sum(x)             # 21 — over everything
tf.reduce_sum(x, axis=0)     # [5, 7, 9] — collapses the rows
tf.reduce_sum(x, axis=1)     # [6, 15]   — collapses the columns

tf.reduce_mean(x)
tf.reduce_max(x)
tf.reduce_min(x)
tf.argmax(x, axis=1)         # index of the maximum, not the value
tf.argmin(x, axis=1)
```

`axis` names the dimension that disappears. On a `(batch, time)` tensor,
`axis=0` averages across the batch and `axis=1` averages across time.

### Reshaping

```python
x = tf.constant([[1, 2, 3, 4], [5, 6, 7, 8]])

tf.reshape(x, (4, 2))
tf.reshape(x, (-1,))         # flatten; -1 means "infer this one"
tf.expand_dims(x, axis=0)    # (2, 4) -> (1, 2, 4)
tf.squeeze(x)                # drop every axis of length 1
```

### Indexing and slicing

```python
x = tf.constant([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

x[0]                                     # first row
x[:, 0]                                  # first column
x[0:2, 1:3]                              # sub-block
tf.gather(x, [0, 2])                     # rows 0 and 2, in that order
tf.boolean_mask(x, [True, False, True])  # rows where the mask is true
```

### Joining

```python
a = tf.constant([[1, 2], [3, 4]])
b = tf.constant([[5, 6], [7, 8]])

tf.concat([a, b], axis=0)   # (4, 2) — joins along an existing axis
tf.concat([a, b], axis=1)   # (2, 4)
tf.stack([a, b], axis=0)    # (2, 2, 2) — creates a new axis
```

## Layers

Keras layers are the building blocks. Each one is a callable that owns its
weights and works out its output shape the first time it sees an input.

### Dense

```python
layers.Dense(units=64, activation='relu', use_bias=True)
```

### Convolutional

```python
layers.Conv2D(filters=32, kernel_size=3, strides=1, padding='same', activation='relu')
layers.Conv1D(filters=64, kernel_size=3, activation='relu')          # sequences, time series
layers.Conv2DTranspose(filters=32, kernel_size=3, strides=2, padding='same')
```

`Conv1D` is the one to reach for on sensor streams: it slides a kernel along
time and leaves the channel axis alone.

### Pooling

```python
layers.MaxPooling2D(pool_size=2, strides=2)
layers.AveragePooling2D(pool_size=2)
layers.GlobalMaxPooling2D()
layers.GlobalAveragePooling2D()   # the usual bridge from a conv stack to a head
```

### Recurrent

```python
layers.LSTM(units=128, return_sequences=True, return_state=True)
layers.GRU(units=64, return_sequences=False)
layers.SimpleRNN(units=32)
layers.Bidirectional(layers.LSTM(64))
```

`return_sequences=True` gives one output per timestep, which is what you want
when stacking recurrent layers or feeding an attention block. `False` gives only
the last step, which is what a classification head wants.

### Normalisation

```python
layers.BatchNormalization()   # statistics over the batch
layers.LayerNormalization()   # statistics over the features of one sample
```

### Regularisation

```python
layers.Dropout(rate=0.5)
layers.SpatialDropout2D(rate=0.2)   # drops whole feature maps
layers.Dense(64, kernel_regularizer=keras.regularizers.l2(0.01))
```

### The rest

```python
layers.Flatten()
layers.Reshape((28, 28, 1))
layers.Embedding(input_dim=10000, output_dim=128)
layers.Attention()
layers.MultiHeadAttention(num_heads=8, key_dim=64)
```

## Three ways to define a model

### Sequential

A straight stack, one input and one output.

```python
model = models.Sequential([
    layers.Dense(128, activation='relu', input_shape=(784,)),
    layers.Dropout(0.2),
    layers.Dense(64, activation='relu'),
    layers.Dense(10, activation='softmax'),
])
```

### Functional

Layers called on tensors, so the graph can branch, merge and skip.

```python
inputs  = keras.Input(shape=(784,))
x       = layers.Dense(128, activation='relu')(inputs)
x       = layers.Dropout(0.2)(x)
x       = layers.Dense(64, activation='relu')(x)
outputs = layers.Dense(10, activation='softmax')(x)

model = models.Model(inputs=inputs, outputs=outputs)
```

### Subclassing

Full control, at the cost of a model Keras can no longer inspect statically.

```python
class MyModel(keras.Model):
    def __init__(self):
        super().__init__()
        self.dense1  = layers.Dense(128, activation='relu')
        self.dropout = layers.Dropout(0.2)
        self.dense2  = layers.Dense(10, activation='softmax')

    def call(self, inputs, training=False):
        x = self.dense1(inputs)
        x = self.dropout(x, training=training)
        return self.dense2(x)

model = MyModel()
```

```{tip} Which one to use
Start with Sequential. Move to Functional the moment you need a skip connection,
a second input, or an intermediate output. Subclass only when the forward pass
has control flow that a static graph cannot express.
```

## Compiling

```python
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy'],
)

# the same thing with objects, which is what you want as soon as you tune anything
model.compile(
    optimizer=keras.optimizers.Adam(learning_rate=0.001),
    loss=keras.losses.SparseCategoricalCrossentropy(),
    metrics=[keras.metrics.SparseCategoricalAccuracy()],
)
```

### Optimisers

```python
keras.optimizers.SGD(learning_rate=0.01, momentum=0.9)
keras.optimizers.Adam(learning_rate=0.001, beta_1=0.9, beta_2=0.999)
keras.optimizers.RMSprop(learning_rate=0.001, rho=0.9)
keras.optimizers.AdamW(learning_rate=0.001, weight_decay=0.01)
```

### Losses

```python
# classification
keras.losses.BinaryCrossentropy()                    # expects probabilities
keras.losses.BinaryCrossentropy(from_logits=True)    # prefer this: no sigmoid, better conditioned
keras.losses.CategoricalCrossentropy()               # one-hot targets
keras.losses.SparseCategoricalCrossentropy()         # integer targets

# regression
keras.losses.MeanSquaredError()
keras.losses.MeanAbsoluteError()
keras.losses.Huber()                                 # quadratic near zero, linear in the tails
```

```{warning} from_logits
If the last layer has a softmax or sigmoid **and** the loss is built with
`from_logits=True`, the activation is applied twice and training quietly does
worse. Pick one: raw logits plus `from_logits=True`, or an activation plus the
default.
```

### Metrics

```python
keras.metrics.Accuracy()
keras.metrics.Precision()
keras.metrics.Recall()
keras.metrics.AUC()
keras.metrics.MeanSquaredError()
keras.metrics.MeanAbsoluteError()
```

## Training

### The short form

```python
history = model.fit(
    x_train, y_train,
    batch_size=32,
    epochs=10,
    validation_data=(x_val, y_val),
    verbose=1,
)
```

### Callbacks

Everything you would otherwise write around the loop — stopping, checkpointing,
scheduling, logging — is a callback.

```python
callbacks = [
    keras.callbacks.EarlyStopping(
        monitor='val_loss',
        patience=3,
        restore_best_weights=True,      # without this you keep the last weights, not the best
    ),
    keras.callbacks.ModelCheckpoint(
        filepath='best_model.keras',
        monitor='val_accuracy',
        save_best_only=True,
    ),
    keras.callbacks.ReduceLROnPlateau(
        monitor='val_loss',
        factor=0.5,
        patience=2,
        min_lr=1e-7,
    ),
    keras.callbacks.TensorBoard(log_dir='./logs'),
]

history = model.fit(
    x_train, y_train,
    batch_size=32,
    epochs=50,
    validation_split=0.2,
    callbacks=callbacks,
)
```

### tf.data

```python
dataset = tf.data.Dataset.from_tensor_slices((x_train, y_train))
dataset = dataset.shuffle(buffer_size=1024).batch(32).prefetch(tf.data.AUTOTUNE)

model.fit(dataset, epochs=10)
```

Order matters. `shuffle` before `batch` shuffles samples; after `batch` it only
shuffles the order of already-formed batches. `prefetch` goes last.

## Evaluating and predicting

```python
loss, accuracy = model.evaluate(x_test, y_test, verbose=0)

predictions = model.predict(x_test)
single      = model.predict(x_test[0:1])   # keep the batch axis
```

## Saving and loading

```python
# whole model
model.save('my_model.keras')      # current format
model.save('my_model/')           # SavedModel directory, for serving
loaded = keras.models.load_model('my_model.keras')

# weights only — needs the same architecture to load into
model.save_weights('model.weights.h5')
model.load_weights('model.weights.h5')

# architecture only
json_config = model.to_json()
loaded      = keras.models.model_from_json(json_config)
```

## A custom training loop

When `fit` is too rigid — two optimisers, an adversarial step, a loss that needs
intermediate activations — write the loop yourself. `GradientTape` records the
forward pass so it can be replayed backwards, and `@tf.function` compiles the
step into a graph.

```python
@tf.function
def train_step(x, y):
    with tf.GradientTape() as tape:
        predictions = model(x, training=True)
        loss = loss_fn(y, predictions)

    gradients = tape.gradient(loss, model.trainable_variables)
    optimizer.apply_gradients(zip(gradients, model.trainable_variables))

    train_loss(loss)
    train_accuracy(y, predictions)

for epoch in range(epochs):
    for x_batch, y_batch in train_dataset:
        train_step(x_batch, y_batch)

    print(f'epoch {epoch + 1}  loss {train_loss.result():.4f}  acc {train_accuracy.result():.4f}')
    train_loss.reset_state()
    train_accuracy.reset_state()
```

Forgetting to reset the metrics at the end of an epoch is the classic bug here:
the numbers become a running average over the whole run and stop moving.

## GradientTape on its own

The tape is not only for training — it computes any derivative.

```python
x = tf.Variable(3.0)

with tf.GradientTape() as tape:
    y = x ** 2

tape.gradient(y, x)          # 6.0

# several variables at once
with tf.GradientTape() as tape:
    y = x1 ** 2 + x2 ** 2

gradients = tape.gradient(y, [x1, x2])
```

A tape is consumed by the first `gradient` call. Pass `persistent=True` if you
need to call it twice.

## Images

```python
from tensorflow.keras.preprocessing import image
from tensorflow.keras.preprocessing.image import ImageDataGenerator

img       = image.load_img('path/to/image.jpg', target_size=(224, 224))
img_array = image.img_to_array(img)
img_array = np.expand_dims(img_array, axis=0) / 255.0

datagen = ImageDataGenerator(
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    horizontal_flip=True,
    zoom_range=0.2,
    rescale=1./255,
)

train_generator = datagen.flow_from_directory(
    'data/train',
    target_size=(224, 224),
    batch_size=32,
    class_mode='categorical',
)
```

## Transfer learning

```python
base_model = keras.applications.MobileNetV2(
    input_shape=(224, 224, 3),
    include_top=False,
    weights='imagenet',
)
base_model.trainable = False        # freeze first, fine-tune later

inputs  = keras.Input(shape=(224, 224, 3))
x       = base_model(inputs, training=False)
x       = layers.GlobalAveragePooling2D()(x)
x       = layers.Dense(128, activation='relu')(x)
outputs = layers.Dense(10, activation='softmax')(x)

model = keras.Model(inputs, outputs)
```

`training=False` on the base model keeps its BatchNormalization layers in
inference mode. Leave it out and the frozen statistics drift while the head
trains — a common source of a model that trains well and evaluates badly.

### Available backbones

```python
keras.applications.VGG16(weights='imagenet')
keras.applications.ResNet50(weights='imagenet')
keras.applications.MobileNetV2(weights='imagenet')
keras.applications.EfficientNetB0(weights='imagenet')
keras.applications.InceptionV3(weights='imagenet')

base_model = keras.applications.ResNet50(
    include_top=False,
    weights='imagenet',
    input_shape=(224, 224, 3),
)
```

## GPU configuration

```python
gpus = tf.config.list_physical_devices('GPU')

# allocate memory as needed instead of taking the whole card at startup
if gpus:
    try:
        for gpu in gpus:
            tf.config.experimental.set_memory_growth(gpu, True)
    except RuntimeError as e:
        print(e)

tf.config.set_visible_devices(gpus[0], 'GPU')

# mixed precision
from tensorflow.keras import mixed_precision
mixed_precision.set_global_policy('mixed_float16')
```

Both `set_memory_growth` and the visible-device list have to be set before any
tensor is created; afterwards they raise.

## Distributed training

```python
strategy = tf.distribute.MirroredStrategy()

with strategy.scope():
    model = create_model()
    model.compile(
        optimizer='adam',
        loss='sparse_categorical_crossentropy',
        metrics=['accuracy'],
    )

model.fit(train_dataset, epochs=10)
```

Everything that creates variables has to happen inside `strategy.scope()`. The
batch size passed to `fit` is the global one, split across replicas.

## Preprocessing utilities

```python
tf.one_hot(indices=[0, 1, 2], depth=3)

# normalisation with statistics learned from the data
norm = layers.Normalization()
norm.adapt(data)

# text
vectorize_layer = layers.TextVectorization(max_tokens=10000, output_sequence_length=100)
vectorize_layer.adapt(text_data)

# a learning-rate schedule passed straight to the optimiser
lr_schedule = keras.optimizers.schedules.ExponentialDecay(
    initial_learning_rate=0.1,
    decay_steps=10000,
    decay_rate=0.96,
)
optimizer = keras.optimizers.Adam(learning_rate=lr_schedule)
```

Preprocessing layers are worth preferring over NumPy: they are part of the saved
model, so the same normalisation ships to production instead of living in a
script somebody has to reimplement.

## Debugging

```python
tf.config.run_functions_eagerly(True)      # step through a @tf.function
tf.print(tensor)                           # prints inside a graph; print() does not
tf.debugging.assert_all_finite(tensor, 'NaN or Inf')

model.summary()
keras.utils.plot_model(model, show_shapes=True, show_layer_names=True)
```

## Activations

```python
layers.Dense(64, activation='relu')
layers.Dense(64, activation='sigmoid')
layers.Dense(64, activation='tanh')
layers.Dense(64, activation='softmax')
layers.Dense(64, activation='elu')
layers.Dense(64, activation='selu')
layers.Dense(64, activation='swish')
```

## Schedules, clipping and custom losses

### Learning-rate schedules

```python
cosine_schedule = keras.optimizers.schedules.CosineDecayRestarts(
    initial_learning_rate=1e-3,
    first_decay_steps=1000,
    t_mul=2.0,     # each restart period is twice as long
    m_mul=0.9,     # each restart starts 10% lower
    alpha=1e-6,
)

step_decay = keras.optimizers.schedules.PiecewiseConstantDecay(
    boundaries=[1000, 3000, 5000],
    values=[1e-3, 1e-4, 1e-5, 1e-6],
)

poly_decay = keras.optimizers.schedules.PolynomialDecay(
    initial_learning_rate=1e-3,
    decay_steps=5000,
    end_learning_rate=1e-6,
    power=2.0,
)

optimizer = keras.optimizers.Adam(learning_rate=cosine_schedule)
```

These are counted in **steps**, not epochs. `decay_steps=5000` at 200 batches an
epoch is 25 epochs.

### Gradient clipping

```python
optimizer = keras.optimizers.Adam(
    learning_rate=1e-3,
    clipnorm=1.0,      # rescale the whole gradient if its norm exceeds this
    clipvalue=0.5,     # clamp each component
)

# by hand, in a custom loop
with tf.GradientTape() as tape:
    loss = compute_loss(model, x, y)

gradients = tape.gradient(loss, model.trainable_variables)
gradients, global_norm = tf.clip_by_global_norm(gradients, clip_norm=1.0)
optimizer.apply_gradients(zip(gradients, model.trainable_variables))
```

### Custom losses

```python
class FocalLoss(keras.losses.Loss):
    """Down-weights easy examples; useful when one class dominates."""

    def __init__(self, alpha=0.25, gamma=2.0):
        super().__init__()
        self.alpha = alpha
        self.gamma = gamma

    def call(self, y_true, y_pred):
        bce        = tf.keras.losses.binary_crossentropy(y_true, y_pred)
        bce_exp    = tf.exp(-bce)
        focal_loss = self.alpha * (1 - bce_exp) ** self.gamma * bce
        return tf.reduce_mean(focal_loss)

model.compile(loss=FocalLoss(alpha=0.25, gamma=2.0), optimizer='adam')

# label smoothing, for over-confident classifiers
model.compile(
    loss=keras.losses.CategoricalCrossentropy(label_smoothing=0.1),
    optimizer='adam',
    metrics=['accuracy'],
)
```

## Custom layers

### A layer with its own weights

Weights go in `build()`, not `__init__()`, so the layer can size them from the
input it is actually given. `get_config()` is what makes the layer survive a
save and reload.

```python
class ScaledDotProductAttention(keras.layers.Layer):
    def __init__(self, d_model: int, **kwargs):
        super().__init__(**kwargs)
        self.d_model = d_model
        self.scale   = tf.math.sqrt(tf.cast(d_model, tf.float32))

    def build(self, input_shape):
        self.Wq = self.add_weight(name='Wq', shape=(input_shape[-1], self.d_model),
                                  initializer='glorot_uniform', trainable=True)
        self.Wk = self.add_weight(name='Wk', shape=(input_shape[-1], self.d_model),
                                  initializer='glorot_uniform', trainable=True)
        self.Wv = self.add_weight(name='Wv', shape=(input_shape[-1], self.d_model),
                                  initializer='glorot_uniform', trainable=True)

    def call(self, query, key, value, mask=None):
        Q = tf.matmul(query, self.Wq)
        K = tf.matmul(key,   self.Wk)
        V = tf.matmul(value, self.Wv)

        scores = tf.matmul(Q, K, transpose_b=True) / self.scale
        if mask is not None:
            scores += (mask * -1e9)

        weights = tf.nn.softmax(scores, axis=-1)
        return tf.matmul(weights, V)

    def get_config(self):
        config = super().get_config()
        config["d_model"] = self.d_model
        return config
```

### A residual block

```python
class ResidualBlock(keras.layers.Layer):
    def __init__(self, filters: int, kernel_size: int = 3, **kwargs):
        super().__init__(**kwargs)
        self.conv1   = layers.Conv2D(filters, kernel_size, padding='same', use_bias=False)
        self.conv2   = layers.Conv2D(filters, kernel_size, padding='same', use_bias=False)
        self.bn1     = layers.BatchNormalization()
        self.bn2     = layers.BatchNormalization()
        self.relu    = layers.ReLU()
        self.skip    = layers.Conv2D(filters, 1, padding='same', use_bias=False)
        self.bn_skip = layers.BatchNormalization()

    def call(self, inputs, training=False):
        x = self.conv1(inputs)
        x = self.bn1(x, training=training)
        x = self.relu(x)
        x = self.conv2(x)
        x = self.bn2(x, training=training)

        skip = self.skip(inputs)
        skip = self.bn_skip(skip, training=training)

        return self.relu(x + skip)
```

The `training` flag has to be threaded through by hand. BatchNormalization and
Dropout behave differently in the two modes, and a layer that swallows the flag
will quietly normalise with batch statistics at inference time.

## Text classification with a pretrained encoder

```python
from transformers import TFAutoModel, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
bert      = TFAutoModel.from_pretrained("distilbert-base-uncased")

def build_text_classifier(num_classes: int = 2):
    input_ids      = keras.Input(shape=(128,), dtype=tf.int32, name="input_ids")
    attention_mask = keras.Input(shape=(128,), dtype=tf.int32, name="attention_mask")

    bert_output = bert(input_ids=input_ids, attention_mask=attention_mask)
    cls_output  = bert_output.last_hidden_state[:, 0, :]      # the [CLS] position

    x       = layers.Dropout(0.3)(cls_output)
    x       = layers.Dense(64, activation='relu')(x)
    outputs = layers.Dense(num_classes, activation='softmax')(x)

    model = keras.Model(inputs=[input_ids, attention_mask], outputs=outputs)
    model.compile(
        optimizer=keras.optimizers.Adam(2e-5),   # small lr: the encoder is already trained
        loss='sparse_categorical_crossentropy',
        metrics=['accuracy'],
    )
    return model

def tokenize_texts(texts: list[str], max_len: int = 128):
    encoding = tokenizer(
        texts,
        max_length=max_len,
        padding='max_length',
        truncation=True,
        return_tensors='tf',
    )
    return encoding["input_ids"], encoding["attention_mask"]

model = build_text_classifier(num_classes=5)
model.summary()
```

## tf.data pipelines that keep the GPU busy

```python
def preprocess_image(path, label):
    image = tf.io.read_file(path)
    image = tf.image.decode_jpeg(image, channels=3)
    image = tf.image.resize(image, [224, 224])
    image = tf.image.random_flip_left_right(image)
    image = tf.image.random_brightness(image, max_delta=0.2)
    image = tf.image.random_contrast(image, 0.8, 1.2)
    return tf.cast(image, tf.float32) / 255.0, label

def create_dataset(file_paths, labels, batch_size=32, is_training=True):
    dataset = tf.data.Dataset.from_tensor_slices((file_paths, labels))
    if is_training:
        dataset = dataset.shuffle(buffer_size=len(file_paths))
    dataset = dataset.map(preprocess_image, num_parallel_calls=tf.data.AUTOTUNE)
    dataset = dataset.batch(batch_size)
    dataset = dataset.prefetch(tf.data.AUTOTUNE)
    return dataset
```

```{warning} Where to put .cache()
`.cache()` placed after a `.map()` that contains random augmentation caches the
augmented tensors, so every epoch after the first sees identical images. Cache
the deterministic part — decode and resize — and apply the random transforms
after it.
```

### TFRecord, when file-per-sample becomes the bottleneck

```python
def create_tfrecord(image_path: str, label: int) -> tf.train.Example:
    image   = tf.io.read_file(image_path).numpy()
    feature = {
        'image': tf.train.Feature(bytes_list=tf.train.BytesList(value=[image])),
        'label': tf.train.Feature(int64_list=tf.train.Int64List(value=[label])),
    }
    return tf.train.Example(features=tf.train.Features(feature=feature))

def parse_tfrecord(example):
    feature_description = {
        'image': tf.io.FixedLenFeature([], tf.string),
        'label': tf.io.FixedLenFeature([], tf.int64),
    }
    parsed = tf.io.parse_single_example(example, feature_description)
    image  = tf.image.decode_jpeg(parsed['image'], channels=3)
    image  = tf.cast(tf.image.resize(image, [224, 224]), tf.float32) / 255.0
    return image, parsed['label']
```

## Export and serving

```python
model.save('saved_model/my_model', save_format='tf')

# an explicit serving signature
@tf.function(input_signature=[tf.TensorSpec(shape=[None, 224, 224, 3], dtype=tf.float32)])
def predict(x):
    return {"output": model(x, training=False)}

tf.saved_model.save(model, 'saved_model/v2', signatures={"serving_default": predict})

# TFLite, for phones and microcontrollers
converter = tf.lite.TFLiteConverter.from_saved_model('saved_model/my_model')
converter.optimizations = [tf.lite.Optimize.DEFAULT]     # dynamic-range quantisation
tflite_model = converter.convert()
with open('model.tflite', 'wb') as f:
    f.write(tflite_model)

# and running it
interpreter = tf.lite.Interpreter(model_path='model.tflite')
interpreter.allocate_tensors()
input_details  = interpreter.get_input_details()
output_details = interpreter.get_output_details()

interpreter.set_tensor(input_details[0]['index'], input_batch)
interpreter.invoke()
output = interpreter.get_tensor(output_details[0]['index'])
```

`Optimize.DEFAULT` quantises the weights to int8 and leaves activations in
float. For a fully integer model — the only kind some microcontroller runtimes
accept — the converter also needs a representative dataset so it can calibrate
the activation ranges.

## Profiling

```python
logs_dir = "logs/profile/" + datetime.now().strftime("%Y%m%d-%H%M%S")
tensorboard_callback = keras.callbacks.TensorBoard(
    log_dir=logs_dir,
    histogram_freq=1,
    profile_batch='500,520',     # skip the warm-up, profile a steady-state window
)

model.fit(train_ds, epochs=10, callbacks=[tensorboard_callback])
# tensorboard --logdir logs/profile
```

```python
with tf.profiler.experimental.Profile("logs/profiler"):
    for step, (x, y) in enumerate(train_ds):
        with tf.profiler.experimental.Trace("train_step", step_num=step):
            train_step(x, y)
        if step == 20:
            break
```

## Hyperparameter search

```python
import keras_tuner as kt

def build_model(hp):
    model = keras.Sequential()
    model.add(layers.Flatten(input_shape=(28, 28)))

    for i in range(hp.Int("num_layers", 1, 4)):
        model.add(layers.Dense(
            units=hp.Int(f"units_{i}", min_value=32, max_value=512, step=32),
            activation=hp.Choice("activation", ["relu", "swish", "elu"]),
        ))
        model.add(layers.Dropout(hp.Float(f"dropout_{i}", 0.0, 0.5, step=0.1)))

    model.add(layers.Dense(10, activation="softmax"))
    model.compile(
        optimizer=keras.optimizers.Adam(hp.Float("lr", 1e-4, 1e-2, sampling="log")),
        loss="sparse_categorical_crossentropy",
        metrics=["accuracy"],
    )
    return model

tuner = kt.BayesianOptimization(
    build_model,
    objective="val_accuracy",
    max_trials=30,
    executions_per_trial=2,
    directory="tuning_results",
)

tuner.search(x_train, y_train, validation_data=(x_val, y_val), epochs=10, batch_size=32)
best_model = tuner.get_best_models()[0]
best_hps   = tuner.get_best_hyperparameters()[0]
print(f"layers {best_hps.get('num_layers')}  lr {best_hps.get('lr'):.5f}")
```

Sample the learning rate with `sampling="log"`. A uniform search between 1e-4
and 1e-2 spends almost every trial above 1e-3.

## The APIs side by side

| Approach | Use for | Flexibility | Code |
| --- | --- | --- | --- |
| Sequential | a straight stack | low | minimal |
| Functional | several inputs or outputs, skip connections | medium | moderate |
| Subclassing | research, control flow in the forward pass | maximum | more |
| `GradientTape` + `tf.function` | custom training loops, RL, GANs | maximum | most |
| `model.fit()` | ordinary supervised training | low | minimal |

## Things worth doing by default

- Build input pipelines with `tf.data`, ending in `.cache().prefetch(AUTOTUNE)`.
- Decorate the training step with `@tf.function`. A graph-compiled step is
  typically several times faster than an eager one.
- Prefer `bfloat16` to `float16` for mixed precision where the hardware supports
  it: the same memory saving, a much wider exponent range, no loss scaling.
- Normalise the inputs, and do it with a `Normalization` layer so the statistics
  are saved with the model.
- Set the seeds — `tf.random.set_seed(42)` and `np.random.seed(42)` — before
  anything else, or nothing is reproducible.
- Watch the gradient norm. Exploding or vanishing norms point at the learning
  rate or the initialisation, not at the architecture.
- Use `EarlyStopping` together with `ReduceLROnPlateau`. It is a dull recipe and
  it is hard to beat.
- Profile before optimising. The bottleneck is usually the input pipeline, not
  the model.
