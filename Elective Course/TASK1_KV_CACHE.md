# Task 1: KV-cache size of Qwen2.5-7B at 8k and 32k tokens

## Model values (from Qwen2.5-7B config.json)

- Layers (L) = 28
- Query heads (H_q) = 28
- KV heads (H_kv) = 4 (grouped-query attention: 7 query heads share 1 KV head)
- Hidden size (d_model) = 3584
- Precision (bf16) = 2 bytes per number
- Batch size = 1

## Formula

```text
head_dim = d_model / H_q
KV cache = 2 * L * H_kv * head_dim * bytes_per_value * tokens
```
(The `2` is for 1 Key vector and 1 Value vector per KV head in each layer.)

## Working

### Step 1: Head dimension
```text
head_dim = 3584 / 28 = 128
```

### Step 2: Bytes per token
```text
bytes per token = 2 * 28 * 4 * 128 * 2
                = 56 * 4 * 128 * 2
                = 224 * 128 * 2
                = 28,672 * 2
                = 57,344 bytes (56 KiB per token)
```

### Step 3: At 8k tokens (8,192 tokens)
```text
KV cache (8k) = 57,344 * 8,192
              = 469,762,048 bytes

In MiB: 469,762,048 / (1024 * 1024) = 448 MiB
In GB:  469,762,048 / 1,000,000,000 = 0.47 GB
```
**8k answer: 448 MiB (0.47 GB)**

### Step 4: At 32k tokens (32,768 tokens)
```text
KV cache (32k) = 57,344 * 32,768
               = 1,879,048,192 bytes

In MiB: 1,879,048,192 / (1024 * 1024) = 1,792 MiB
In GiB: 1,792 / 1024                  = 1.75 GiB
In GB:  1,879,048,192 / 1,000,000,000 = 1.88 GB
```
**32k answer: 1.75 GiB (1.88 GB)**
