# Merlin's Code

By IceyByte Software. A game and app code maker for Windows with its own AI. Tell it what you want, and it writes and edits the code, runs it, and helps you make games and apps. You can also talk to it (experimental).

**It's all local.** The AI runs on your own PC, not in the cloud. You need the internet to download the parts and updates, not to use the AI.

**It has its own custom engine.** The coding AI runs on an engine made for this app. It shares the work between your graphics card, processor, RAM and SSD, so a big model can run on a normal gaming PC.

## What it can do

- **Write code and make games and apps:** say what you want, and it writes the code, runs it and fixes mistakes. It asks before it changes files or runs commands, unless you turn that off.
- **See pictures:** add a photo, a drawing or a screenshot, and the AI looks at it. It can also check pictures in your project.
- **Add things to the chat:** the + button adds pictures, text files and whole folders.
- **Talk and dictation:** the microphone button writes down what you say. The mouth button lets you talk hands-free and hear the answer (experimental). It knows words such as Godot, Unity, Blender and ComfyUI.
- **Keep adding:** send more messages while the AI is still working.
- **Make game art and sound:** pictures, sound effects, music, voices and 3D models, with ComfyUI and Blender as extra downloads.
- **Make short videos:** clips of up to 10 seconds from a description or a picture, for example for a game intro.
- **Work with your engine:** web games, Godot and Unity projects.
- **Use your Ollama models (optional):** if you have Ollama, its models show up in the model list next to the app's own.
- **Put an AI into your own programs:** the app can add its model server to your project, so your program has its own AI on the PC.
- **Many kinds of AI models (new):** the app's own engine now runs 38 kinds of GGUF models, up from 6. See "Which models it runs" below.
- **Explore models:** find and download more AI models inside the app.
- **My models (new):** see all AI models on your PC with their size, and remove the ones you no longer need.
- **Go back:** it saves checkpoints of your project, so you can undo what the AI did.

> **Early test version.** It has only been used on one PC so far. Expect rough edges.

> **Use an SSD.** A fast SSD is strongly recommended for the AI model. The engine reads from it while the AI works. A hard drive should work too, but at a much slower pace (not tested).

> **Big downloads.** The app itself is only about 10 MB, but it needs an AI model of **13 or 19 GB** to work. Everything together is about 107 GB. The app shows the size and asks before each download, and you can pause and resume. Press Download on several, and they are downloaded one after another.

## Start

1. Download `MerlinsCode-1.5.1.zip` from [Releases](https://github.com/vampyer/merlins-code/releases/latest).
2. Unpack the whole folder to a place you can write to, such as Documents. Not Program Files.
3. Open `MerlinsCode.exe`. Windows may warn you, because the app is not digitally signed.
4. Get an AI model in **Settings** under **Downloads**. Everything else there is optional.

When the app opens, it loads the AI you used last and gets it ready. The first time takes about a minute, later it is faster. In **Settings** you can choose another AI or turn this off.

## Download sizes

**You need one of these AI models.** The add-on for seeing pictures (0.6 GB) comes along with it:

| AI model | Download |
| --- | --- |
| Better: best answers | 18.7 GB |
| Faster: about twice as fast, more mistakes | 12.9 GB |

**Optional:**

| Part | Download | With the parts it needs |
| --- | --- | --- |
| Seeing pictures: add-on for the main Qwen AI, both sizes | 0.6 GB | |
| Dictation (English) | 0.5 GB | |
| Natural voices for talk mode (Windows voices need no download) | 0.4 GB | |
| Programming tools: Node.js, Python, Git, C++ | 0.3 GB | |
| Blender | 0.4 GB | |
| Godot | 0.1 GB | |
| ComfyUI, needed for everything below | 2.0 GB | |
| Pictures | 21.1 GB | 23.2 GB |
| Quick pictures, for drafts | 7.4 GB | 9.4 GB |
| Sound effects | 3.5 GB | 5.5 GB |
| Videos | 18.8 GB | 20.9 GB |
| Music | 10.0 GB | 12.1 GB |
| Voices (English) | 2.1 GB | 4.2 GB |
| 3D models from pictures (needs Pictures and Blender) | 8.5 GB | 32.1 GB |

Shared parts are only downloaded once. Keep some extra disk space free, because some parts are unpacked after the download.

## Speed

Measured on one gaming laptop (Ryzen 7 8745HX, RTX 5060 Laptop with 8 GB, 16 GB of RAM, SSD) with the bigger AI model. Your PC may be faster or slower.

| | Before 1.2.0 | 1.2.0 |
| --- | --- | --- |
| AI ready after opening, the first time | 73 seconds | 73 seconds |
| AI ready after opening, later | 73 seconds | 12 to 25 seconds |
| First words after your first message | 15 seconds | about 2 seconds |

**How it opens faster:** the app now saves what the AI has read, its instructions and your chat, and puts it back the next time. For an unchanged chat that takes about 2 seconds instead of about 64 seconds of reading. If you chatted more since then, it only reads the new part.

**Long chats stay fast:** the AI works with the newest part of a chat and short notes about the rest, so it can forget small details from earlier. You still see the whole chat.

**Long programs:** one answer can be up to about 13,000 tokens at the conversation length of 32768, and about half of that at 16384. A file that is longer than that is written in several parts, without you having to do anything. A program of 500 lines takes roughly 10 minutes to write.

**Memory:** the app itself uses about 23 MB. The bigger AI model uses about 11 GB of RAM and most of an 8 GB graphics card while it is loaded, the same as before. The saved reading takes up to about 600 MB on the disk.

It writes about 6 to 10 tokens (pieces of words) per second. The first look at a picture takes up to a minute.

**Videos:** a small 2 second draft takes about 1 minute, 5 seconds in 1280 x 704 about 3 minutes, and 10 seconds about 8 minutes. In our first tests 5 seconds took 16 minutes. FastWan, an add-on for the Wan 2.2 5B video AI, made it faster: it draws in 3 steps instead of 20. It is part of the Videos download. A video that starts from your own picture can't use it, so 5 seconds take about 15 minutes. These times are from a PC with an RTX 5060 Laptop card (8 GB).

## Explore models

**Settings**, **Explore models** has two separate lists:

- **For the app's own engine (GGUF):** search Hugging Face. You see downloads, licence, size, and roughly whether a file fits your PC. Models the engine can't run are left out, and the 4-bit file with a good balance is on top.
- **For Ollama:** see the next section.

Anyone can upload models to these sites, so check who made a model and its licence first.

## Which models it runs

The app's own engine reads GGUF files, in one piece or split over several files:

- **Ordinary models:** Llama, Mistral, Ministral 3, Qwen 2, 2.5, 3, 3.5 and 3.6, Gemma 1 to 3, Phi 3 and 4, Granite, OLMo 2, SmolLM 3, GLM 4, InternLM 2, EXAONE 3 and 4, Command R, Cohere 2, Seed-OSS, ERNIE 4.5, Arcee, StableLM 2, StarCoder 2, Hunyuan, MiniCPM and Nemotron
- **Expert models** (big models that only use a part of themselves for each word): Qwen 2, 3, 3.5, 3.6 and Qwen 4 (35B-A3B), Mixtral, OLMoE, Granite, ERNIE 4.5, Ling 2, GLM 4.5, dots.llm1, Hunyuan A13B and gpt-oss

Good to know:

- **Coding agent:** it needs a model that uses tools the way Qwen does. Most of the others can only chat, on the Model server page or in your own programs.
- **How it was tested:** Llama, Qwen 3.6, Qwen 4, Granite 3.1 and gpt-oss 20B were run as real models. The others were only checked with tiny test models, so please report problems.
- **Speed** of the bigger ones on the gaming laptop under "Speed": gpt-oss 20B writes about 4 to 6 tokens per second, Qwen 4 (2-bit) about 6.
- **Not yet:** DeepSeek 2 and 3, Gemma 4, and 1-bit and 2-bit "IQ" files. A model that doesn't fit is refused with the reason.

## Ollama models (optional)

The app has its own engine and does not need Ollama. But if you already use [Ollama](https://ollama.com), you can pick its models too:

1. Start Ollama.
2. In Merlin's Code, click the model name at the bottom left. Ollama models have "(Ollama)" behind their name.
3. Choose one and a conversation length of 16384 or more, then press Load model.

- Only models that can use tools work, because the agent needs them. The window names the ones that can't.
- Ollama's cloud models are left out, so everything stays on your PC.
- These models run in Ollama's engine, so the numbers under Speed are not about them.
- To get a new one, open **Settings**, **Explore models**, **For Ollama**. A button opens the search on ollama.com. Enter the name you found there, and the app shows the size and asks before Ollama downloads it.
- This is new. It was tested with Ollama 0.40.26 and two small models (qwen3:4b and llama3.2:3b). Very small models make more mistakes as an agent. Please report problems.

## An AI inside your own programs

Merlin's Code comes with **Merlin's Model Server**. It only runs an AI model, on the same custom engine, so other programs can use it. There are two versions in `Tools\modelserver`:

- `ModelServer.exe` has a window: choose a model, load it and copy the address.
- `ModelServer-cli.exe` is for the command line and for building into your programs. It is one small file (2.5 MB).

Ask the AI for a program with its own AI, or press **Add to project** in **Settings** under **Stacks**. This puts the command line version into the folder `ai` of your project, with instructions and ready-made files for Python and Node.js, so your program can ask its AI with one line of code.

- Programs use it like an OpenAI-style server, at `http://localhost:8770/v1`. No key is needed, and only programs on the same PC can reach it.
- It uses the graphics card, RAM and processor. A model that doesn't fit into memory is refused, unless you allow the SSD, which is much slower.
- It runs many kinds of models as .gguf files, also 4-bit ones. See "Which models it runs" above.
- **Your program doesn't have to include a model.** The first time someone uses its AI, a window looks at the memory of that PC and suggests a model that fits. They can download it, choose a smaller, bigger or uncensored one, search for another, or use a file they already have. Models can be several GB.
- You can also deliver a model with your program: put it into `ai\models`. Check its licence first.
- Most PCs don't have enough memory for the AI of Merlin's Code and a second one at the same time.

## Talk mode (experimental)

Press the mouth button next to the message box, or F8, and speak. The app does the work and answers out loud. It needs the Dictation download.

This feature is new and has only been tried with one headset so far, so it may mishear you or react to its own voice. Headphones help. Before it runs a command it asks, unless you chose "Don't ask".

## Needs

- 64-bit Windows with Microsoft Edge, and a processor with AVX2
- 16 GB of RAM. The AI uses most of it while it is loaded. A graphics card makes it faster.
- A fast SSD for the AI model is strongly recommended
- An NVIDIA card with 8 GB and Windows 11 for making pictures, sounds, music, videos, voices and 3D models from pictures

## What's new

**1.5.1**
- My models, in Settings: all AI models on your PC with their size, and a button to remove the ones you no longer need. It asks first, because a removed model is deleted for good. This list also shows models in the folders of LM Studio and Hugging Face. Ollama models are removed in Ollama.
- Fixed: very big projects got no checkpoints ("This project is too big for checkpoints"). Now the smallest files are saved first, up to 2 GB, which normally includes all the code. The biggest files are left out, and going back does not touch them.
- Folders that Unity, Unreal, Godot, Rust and Gradle make again by themselves are left out of checkpoints and search.
- Fixed: saving a game as a zip did not work with files over 2 GB.

**1.5.0**
- The app's own engine now runs 38 kinds of AI models, up from 6. New are Gemma, Phi, GLM, Mixtral, Granite, gpt-oss, Qwen 4 (35B-A3B) and many more. See "Which models it runs" above.
- It also reads more number formats: Q4_0, Q4_1, Q5_0, Q5_1, IQ3_XXS, IQ4_NL, BF16 and MXFP4, and models that are split over several files.
- gpt-oss thinks first and then answers, and the thoughts are shown separately.
- The engine reads long texts a little faster with some big models.
- Fixed: with no file open, the welcome picture covered the preview of what the AI wanted to write.

**1.4.0**
- Ollama models: if Ollama is running, its models show up in the model list. The app's own engine stays the default, and you don't need Ollama. See "Ollama models" above.
- Long chats, long files, pictures and stopping are built to work with them too.
- Ollama can be installed under Settings, Stacks.
- Explore models, in Settings: find more models for the app's own engine on Hugging Face, and get models for Ollama by name. The two are listed separately.
- Merlin's Model Server is included, with a window and for the command line. The AI can build it into your programs, so they have their own AI. See "An AI inside your own programs" above. On the first start, people choose a model that fits their PC.

**1.3.3**
- The first time you open the app, and once after each update, a window shows where to find Downloads, Stacks and Updates, with a button for each.

**1.3.2** (there was no 1.3.1)
- Fixed: the AI could not finish big programs. Every answer stopped after 6,000 tokens, the file it was writing was lost, and "continue" began again from zero. This looked as if the chat was full, but it was not.
- Answers can now be about twice as long when the conversation length is 32768.
- If a file is still too long for one answer, the part that is written is saved, and the AI adds the rest by itself. It has a new tool for adding text to the end of a file.
- If a step can't be read or is too long, the AI does it again in smaller steps instead of stopping.
- Long chats are summed up earlier, so there is room for a long answer. You don't need to start a new chat. In our test a summary took about 2 minutes, plus about 2 minutes until the AI had read the shorter chat.
- Fixed: a chat with a lot of code could end with "The conversation is longer than the context size". The app now counts better, and if it still happens, it sums up and tries again by itself.
- The notes the AI keeps about older messages hold more: more of your first and newest requests, and which files it wrote or changed.
- Downloads and Stacks are now in Settings, next to the general settings. While something is downloading, the Settings button shows how far it is.
- Chats that got stuck this way are cleaned up when you open them. You can go on in the same chat.

**1.3.0**
- Videos: ask the AI for a short clip, for example "make a 10 second intro of a dragon flying over a castle". Up to 10 seconds in 1280 x 704, or a quick small draft first. It is an extra download (18.8 GB) and runs on your own PC, like everything else.
- Above 5 seconds the app makes two clips and joins them by itself. The second one continues where the first one ends, and they fade into each other.
- A video can start from one of your own pictures. That takes about five times as long.
- The app checks each new video for hard flashing and tells the AI, so it can warn you.
- The AI saves the clip in `assets/videos` and can put it into a web game, with a key to skip it.
- The Assets tab shows videos and plays them.
- Godot can only play .ogv videos. In a Godot project the app converts each new clip by itself, and in the Assets tab you can convert any mp4. This uses Godot 4.5 or newer and needs no other download.
- If the memory fills up while something is made, the app now says so.
- Good to know: videos have no sound, and the AI can't draw readable text, so put titles and logos over them. It sometimes adds things you didn't ask for. The chat AI pauses while a video is made, because both need the graphics card.

**1.2.1**
- Stacks: programs such as TypeScript, PHP and Docker can be installed without an open project. Frameworks such as React and Django ask you to open a project folder first. Before, these buttons were just gray.
- Downloads: press Download on several parts, and they are downloaded one after another. A failed one no longer stops the rest.

**1.2.0**
- The AI can see pictures. The + button adds pictures, text files and folders to the chat.
- Send more messages while the AI is still working.
- Opens and answers faster, and long chats stay fast (see Speed).
- Choose in Settings which AI loads when the app opens, or turn that off.
- New microphone and mouth buttons.
- Talk mode repeats itself less, and speech is written down more accurately.
- Blender and ComfyUI work in every kind of project.

**1.1.0**
- Talk mode (experimental): speak hands-free and hear the answer. Optional natural voices.
- Past chats are kept.
- The AI model gives RAM back when other programs need it.

## Good to know

- The parts come from their makers. Each has its own licence, shown before the download.
- The AI models are uncensored and make mistakes. Check their work.
- Your projects, chats and settings stay on your PC.
- To open faster, the app saves what the AI has read, including text from your chats, encrypted in `data\memory`. Deleting a chat does not remove it from there. You can delete that folder at any time.
- Unity and Aseprite are not included. The app works without them.
