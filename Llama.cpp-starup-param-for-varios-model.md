llama-server --host 192.168.0.55 -t 8 --no-mmap  --numa distribute --port 6155  --ctx-size 65536 -m /ai/models/HY-MT1.5-7B-Q8_0.gguf -ngl 130  -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.6 --repeat-penalty 1.05 --device CUDA0 --predict 22512


llama-server -m /ai/models/Ministral-3-8B-Instruct-2512-Q8_0.gguf -ngl 130 -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.95 --device CUDA1 --host 192.168.0.55 --port 6150 --ctx-size  65536 --repeat-penalty 1.4 --repeat-last-n 2 --predict 22512 --no-mmap  --numa distribute --reasoning-format none --cache-type-k q8_0 --jinja


llama-server -m /ai/models/Nemotron-3-Nano-30B-A3B-UD-Q4_K_XL.gguf -ngl 130 -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.95 --device CUDA0 --repeat-penalty 1.4 --repeat-last-n 2 --predict 22512 --no-mmap -fa on --numa distribute --reasoning-format none --cache-type-k q8_0 --jinja --reasoning-budget 0


llama-server -m /ai/models/GigaChat-20B-A3B-instruct-v1.5-q6_K.gguf  -ngl 130 -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.95 --device CUDA1 --repeat-penalty 1.4 --repeat-last-n 2 --predict 22512 --no-mmap  --numa distribute --reasoning-format none --cache-type-k q8_0 --jinja -fa auto --reasoning-budget 0