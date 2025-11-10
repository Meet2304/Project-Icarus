# Quick Fixes Reference - LSTM v0.1 → v0.3

## 🔥 The ONE Critical Fix

If you only make ONE change, make this one:

```python
# CRITICAL: Add class weights to handle imbalance
from sklearn.utils.class_weight import compute_class_weight

# Compute balanced weights
y_indices = np.argmax(y_train, axis=1)
class_weights_array = compute_class_weight(
    class_weight='balanced',
    classes=np.unique(y_indices),
    y=y_indices
)
class_weights = {i: weight for i, weight in enumerate(class_weights_array)}

# MUST pass to fit()
model.fit(
    X_train, y_train,
    class_weight=class_weights  # ← THIS FIXES THE MAIN ISSUE!
)
```

**Why**: Without this, model predicts only majority class (HMSL).

---

## 📋 Quick Checklist - Apply These in Order

### Priority 1: CRITICAL (Apply These First)
- [ ] ✅ Add class weights to `model.fit()`
- [ ] ✅ Use chronological split (no shuffle for time series)
- [ ] ✅ Add gradient clipping to optimizer

### Priority 2: IMPORTANT (Significant Impact)
- [ ] 🔵 Use Bidirectional LSTM
- [ ] 🔵 Increase sequence length (10 → 20)
- [ ] 🔵 Add L2 regularization
- [ ] 🔵 Use Nadam instead of Adam

### Priority 3: NICE-TO-HAVE (Incremental Improvements)
- [ ] 🟢 Add more LSTM layers
- [ ] 🟢 Add GaussianNoise layer
- [ ] 🟢 Progressive dropout rates
- [ ] 🟢 Increase batch size

---

## ⚡ Code Snippets - Copy & Paste

### 1. Class Weights (CRITICAL)
```python
from sklearn.utils.class_weight import compute_class_weight

y_indices = np.argmax(y_train, axis=1)
class_weights_array = compute_class_weight('balanced', 
                                           classes=np.unique(y_indices), 
                                           y=y_indices)
class_weights = {i: w for i, w in enumerate(class_weights_array)}

# In model.fit()
history = model.fit(X_train, y_train, class_weight=class_weights)
```

### 2. Chronological Split (CRITICAL)
```python
# DON'T DO THIS for time series:
# X_train, X_test = train_test_split(X, shuffle=True)  ❌

# DO THIS instead:
train_size = int(0.7 * len(X))
val_size = int(0.15 * len(X))

X_train = X[:train_size]
X_val = X[train_size:train_size + val_size]
X_test = X[train_size + val_size:]
```

### 3. Gradient Clipping (CRITICAL)
```python
from tensorflow.keras.optimizers import Nadam

optimizer = Nadam(learning_rate=0.0005, clipnorm=1.0)
model.compile(optimizer=optimizer, loss='categorical_crossentropy')
```

### 4. Bidirectional LSTM (IMPORTANT)
```python
from tensorflow.keras.layers import Bidirectional, LSTM

# Replace:
# model.add(LSTM(128, return_sequences=True))

# With:
model.add(Bidirectional(LSTM(128, return_sequences=True)))
```

### 5. L2 Regularization (IMPORTANT)
```python
from tensorflow.keras import regularizers

model.add(LSTM(
    128, 
    return_sequences=True,
    kernel_regularizer=regularizers.l2(0.001),
    recurrent_regularizer=regularizers.l2(0.001)
))
```

### 6. Longer Sequences (IMPORTANT)
```python
# Change from:
# TIME_STEPS = 10

# To:
TIME_STEPS = 20  # Better temporal context
```

---

## 🎯 Before/After Comparison

### Before (v0.1) - BROKEN
```python
# NO class weights
model.fit(X_train, y_train)  # ❌

# Random shuffle
train_test_split(X, shuffle=True)  # ❌

# No gradient clipping
Adam(lr=0.001)  # ❌

# Simple LSTM
LSTM(128)  # ⚠️
```

### After (v0.3) - FIXED
```python
# WITH class weights
model.fit(X_train, y_train, class_weight=class_weights)  # ✅

# Chronological split
X_train = X[:train_size]  # ✅

# Gradient clipping
Nadam(lr=0.0005, clipnorm=1.0)  # ✅

# Bidirectional LSTM
Bidirectional(LSTM(128))  # ✅
```

---

## 🔍 How to Verify It's Working

### During Training:
```
Epoch 1: loss: 2.5 → val_loss: 2.3  ✅ Both decreasing
Epoch 5: loss: 1.2 → val_loss: 1.4  ✅ Reasonable gap
```

**Red flags:**
- Loss > 100 → Class imbalance not handled ❌
- Val_loss >> loss → Overfitting ⚠️
- Loss not decreasing → Learning rate too high/low ⚠️

### After Training:
```python
# Check predictions distribution
y_pred = np.argmax(model.predict(X_test), axis=1)
print(np.bincount(y_pred))

# Should see ALL classes represented:
# [2500, 150, 1800, 5000, 200]  ✅ Good
# [0, 0, 0, 10000, 0]            ❌ Still broken
```

---

## 💊 Quick Diagnosis Guide

| Symptom | Cause | Fix |
|---------|-------|-----|
| Model predicts only 1 class | No class weights | Add `class_weight=` to fit() |
| Loss > 1000 | Class imbalance | Add class weights |
| Val accuracy >> Test accuracy | Data leakage | Use chronological split |
| Loss explodes (NaN) | Exploding gradients | Add gradient clipping |
| Overfitting (val_loss increases) | Not enough regularization | Add L2, dropout, batch norm |
| All classes 0% except one | Severe imbalance | Double-check class weights applied |

---

## 🚀 Minimal Working Example

**Absolute minimum changes to fix v0.1:**

```python
from sklearn.utils.class_weight import compute_class_weight
from tensorflow.keras.optimizers import Nadam

# 1. Compute class weights (CRITICAL)
y_indices = np.argmax(y_train, axis=1)
class_weights = {i: w for i, w in enumerate(
    compute_class_weight('balanced', classes=np.unique(y_indices), y=y_indices)
)}

# 2. Add gradient clipping (CRITICAL)
optimizer = Nadam(learning_rate=0.0005, clipnorm=1.0)
model.compile(optimizer=optimizer, loss='categorical_crossentropy', metrics=['accuracy'])

# 3. Train with class weights (CRITICAL)
history = model.fit(
    X_train, y_train,
    validation_data=(X_val, y_val),
    epochs=50,
    batch_size=128,
    class_weight=class_weights  # ← MUST HAVE THIS
)
```

**These 3 changes alone should:**
- Reduce loss from 104,396 → < 10
- Increase accuracy from 44% → ~60-70%
- Enable prediction of ALL classes

---

## 📞 Troubleshooting FAQs

**Q: Model still predicts only one class after adding class weights?**
A: Verify class_weight is actually passed to fit():
```python
print(class_weights)  # Should show all 5 classes
# Then in fit():
model.fit(..., class_weight=class_weights, verbose=1)
```

**Q: Loss is still very high (>100)?**
A: Check:
1. Is `class_weight=` in the fit() call?
2. Are labels one-hot encoded correctly?
3. Is loss function `categorical_crossentropy`?

**Q: Val_loss much higher than train_loss?**
A: Add more regularization:
```python
model.add(Dropout(0.4))
model.add(BatchNormalization())
```

**Q: Training is unstable (loss jumps around)?**
A: Lower learning rate:
```python
optimizer = Nadam(learning_rate=0.0001)  # Lower from 0.0005
```

---

## ✅ Success Criteria

Your model is fixed when you see:

```
Classification Report:
              precision    recall  f1-score   support
  IDLE_HOVER     0.75      0.68      0.71     13711  ✅ Non-zero!
      ASCEND     0.65      0.58      0.61       787  ✅ Non-zero!
        TURN     0.72      0.81      0.76      7526  ✅ Non-zero!
        HMSL     0.78      0.85      0.81     18481  ✅ Still good
     DESCEND     0.61      0.55      0.58       903  ✅ Non-zero!
```

**Key indicators:**
- ✅ All classes have precision/recall > 0
- ✅ Loss < 10
- ✅ Accuracy > 60%

---

**Remember**: The #1 fix is **class weights**. Everything else is optimization!
