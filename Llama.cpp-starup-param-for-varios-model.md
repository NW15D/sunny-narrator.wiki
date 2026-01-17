ai/llama.cpp/build/bin/llama-server --host 192.168.0.55 -t 8 --no-mmap  --numa distribute --port 6155  --ctx-size 65536 -m /ai/models/HY-MT1.5-7B-Q8_0.gguf -ngl 130  -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.6 --repeat-penalty 1.05 --device CUDA0 --predict 22512

/ai/llama.cpp/build/bin/llama-server -m /ai/models/Nemotron-3-Nano-30B-A3B-UD-Q4_K_XL.gguf -ngl 130 -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.95 --device CUDA0 --repeat-penalty 1.6 --repeat-last-n 2 --predict 22512 --no-mmap -fa auto --numa distribute --reasoning-format none  --jinja --reasoning-budget 0 --no-repeat-ngram-size 5 


/ai/llama.cpp/build/bin/llama-server -m /ai/models/GigaChat-20B-A3B-instruct-v1.5-q6_K.gguf  -ngl 130 -np 2 -cb --top-k 20 --min-p 0.1 --top-p 0.85 --device CUDA1 --repeat-penalty 1.4 --repeat-last-n 2 --predict 22512 --no-mmap  --numa distribute --reasoning-format none --cache-type-k q8_0 --jinja -fa auto --reasoning-budget 0 --no-repeat-ngram-size 5

/ai/llama.cpp/build/bin/llama-server --host 192.168.0.55 -t 8 --no-mmap  --numa distribute --port 6156  --ctx-size 32768 -m /ai/models/translategemma-12b-it-q8_0.gguf -ngl 130  -np 1 --top-k 20 --min-p 0.1 --top-p 0.95 --prio 2 --repeat-penalty 1.3 --repeat-last-n 3 --device CUDA0  --swa-full --reasoning-format none --predict 22512 --no-mmap  --numa distribute  --cache-type-k q8_0 -fa auto --reasoning-budget 0
