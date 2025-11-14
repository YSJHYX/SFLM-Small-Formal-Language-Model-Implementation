# SFLM-Small-Formal-Language-Model-Implementation

**Task Completed**：
- Implement the forward propagation of the self-attention layer
- Complete the full forward computation of the `SFLM` Transformer model
- Successfully train the model to learn the syntactic constraints of the formal language L

```
SFLM-Formal-Language-Model/
├── src/
│   ├── model.py              # Core code part completed
│   │   ├── SelfAttention.forward()  # Self-attention implementation
│   │   └── SFLM.forward()           # Model forward propagation
│   ├── utils.py              # tools provided
│   └── __pycache__
├── train.py                  # training script provided
├── infer.py                  # infering script provided
├── requirements.txt          # requirments
├── model.sav                # The model weights I trained
└── README.md               # Project statement
```

## SFLM Model Structure

The formal language L to be modeled is defined as

$$
L = \{ s \mid s \in \{a, b, c\}^*, \text{ and it meets the following two conditions} \}
$$

### Constraint Conditions

1. **Character quantity constraint**  
   $\text{count}(a) + \text{count}(b) = \text{count}(c)$  
   （The sum of the number of characters' a 'and' b 'in a string is equal to the number of characters' c'）

2. **String Length Constraint**  
   $|s| \leq 20$  
   （The total length of the string can not exceed 20 characters）

## ✅ Valid Examples

The following strings **belong to** language L：
- `"aabbcccc"` ✓ ($2_a + 2_b = 4_c$)
- `"abc"` ✓ ($1_a + 1_b = 2_c$)
- `"ccab"` ✓ ($1_a + 1_b = 2_c$)

## ❌ Invalid Examples

The following strings **do not belong to** the language L：
- `"cccab"` ✗ ($1_a + 1_b \neq 3_c$)
- `"aab"` ✗ ($2_a + 1_b \neq 0_c$)
- `"bbcc"` ✗ ($0_a + 2_b \neq 2_c$)

## 🎯 Target

Train the SFLM model to enable it to：
- **Learn Language L's grammar constraint**
- **Complete the string that conforms to the constraint according to the input prompt**
- **Generate diverse and valid sequences**

## 🧐 Usage

To install dependencies for this Assignment, run

```$ pip3 install -r requirements.tx```

To train your own SFLM model with the default option by running:

```$ python3 train.py```

For more available configurations, check

```$ python3 train.py -h```

You can interact with your saved model, by run

```$ python3 infer.py```

This will load model from the default path. To specify the model file, run

```$ python3 infer.py --save-path <path_to_your_model```

