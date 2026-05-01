**Authors:** Dusan Djordjevic

## Launching the AI Model

AI² runs a local language model served through llama.cpp. The model files are hosted on Hugging Face.

### Getting the model from Hugging Face.

Download the model from Hugging Face: [Qwen3.5-4B](https://huggingface.co/Jackrong/Qwen3.5-4B-Claude-4.6-Opus-Reasoning-Distilled-GGUF/tree/main).

<img width="960" alt="Jackrong_Qwen3 5-4B-Claude-4 6-Opus-Reasoning-Distilled-GGUF at main - Opera 5_1_2026 10_56_48 AM" src="https://github.com/user-attachments/assets/a57327a3-3d80-4387-89bf-288321cf4e54" />

Click and download the Qwen3.5-4B.Q4_K_S.gguf and mmproj-BF16.gguf versions. Place them in a location you can easily reference in the command line.

### Installing llama.cpp

The next step is to install llama.cpp in order launch the model locally. For windows users, run the following command to install llama.cpp on your device:

```sh
winget install llama.cpp
```

For other operating systems, refer to llama.cpp installation guide: [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md)

### Run the model locally

With llama.cpp installed and model downloaded onto your device, you can now run the model locally. On Windows OS, use the following command in powershell to launch the model:

```sh
llama-server --model path_to_your_model\Qwen3.5-4B.Q4_K_M.gguf --mmproj path_to_your_mmproj\mmproj-BF16.gguf --port 8080
```

Once the server starts successfully, you should see the following in your terminal:

<img width="960" alt="image" src="https://github.com/user-attachments/assets/59d6dccf-91fc-4f05-94f3-ef2d0ff3eec3" />

Congratulations! You have successfully launched the model.