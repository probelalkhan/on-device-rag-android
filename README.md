# Build Offline AI Apps on Android with Gemma 4 and RAG

Learn to build an on-device RAG app on Android with Kotlin and Gemma 4. This free course includes videos and source code for running Gemma with LiteRT LM, searching with EmbeddingGemma, and indexing PDFs locally. We build toward an app that answers questions from your private documents without sending them to a cloud model.

**[Explore the free course](https://simplifiedcoding.net/courses/on-device-rag-android-gemma)** · **[Watch the course promo](https://www.youtube.com/watch?v=8j_KOA8Y4bU)**

[![Building an on-device RAG app on Android with Gemma course promo](images/on-device-rag-android-gemma-promo.jpg)](https://www.youtube.com/watch?v=8j_KOA8Y4bU)

## Start the course

**Five episodes are live.** Watch them in order to follow the path from local inference to PDF retrieval. Each episode below links to its video and companion resources.

[Watch the full YouTube playlist](https://www.youtube.com/playlist?list=PLcjVAu8gHLso). The [course page on Simplified Coding](https://simplifiedcoding.net/courses/on-device-rag-android-gemma) lists each episode as it is published.

## How on-device RAG works on Android

Retrieval-Augmented Generation (RAG) searches your documents before asking a model to write an answer. The retrieved passages give Gemma evidence it would not otherwise have about your files.

```text
PDF → extract text → overlapping chunks → embeddings and local storage
                                              ↓
Question → semantic search + BM25 → selected evidence → Gemma → answer
```

Gemma generates text. EmbeddingGemma turns text into vectors for semantic search. BM25 scores matching words, and hybrid search combines the semantic and keyword rankings.

The first five episodes cover the pipeline overview, running Gemma locally, semantic search, PDF indexing, and hybrid retrieval. The Episode 5 project returns source passages from a selected PDF. It does not yet pass those passages to Gemma or generate answers.

The local workflow can run offline once the required model files are available and the documents have been indexed. Model downloads need an internet connection. Speed, memory use, and answer quality depend on the model, device, and evidence retrieved.

## Episodes and source code

### 1. Can Android Run AI Without the Internet? Gemma + RAG

See the complete idea behind on-device RAG: search private files first, then give the relevant evidence to a model running on the phone. This episode introduces the pipeline and the app the series works toward.

[Watch Episode 1](https://www.youtube.com/watch?v=u9MiItZAkZM) · [On-device RAG overview and slides](1-can-android-run-ai-without-the-internet-gemma-rag)

### 2. Can You Run Gemma 4 Directly on Android?

Run Gemma 4 on an Android phone with LiteRT LM, stream its replies, and keep a conversation going. The episode includes a starter project and a completed local chat app.

[Watch Episode 2](https://www.youtube.com/watch?v=XGB6KkobRrI) · [Gemma 4 chat app and setup](2-can-you-run-gemma-4-directly-on-android)

### 3. Build Semantic Search on Android with EmbeddingGemma

Search a small collection by meaning with EmbeddingGemma, cosine similarity, and Top K. Then try a question with no relevant result and use a similarity threshold to reject weak matches. A nearest result is not automatically a useful one.

[Watch Episode 3](https://www.youtube.com/watch?v=PIa4nONPc8M) · [Semantic search demo and setup](3-build-semantic-search-on-android-with-embeddinggemma)

### 4. How to Chunk PDFs for RAG on Android Without Losing Context

Import a text-based PDF, extract its text, split it into overlapping chunks, create embeddings, and save everything in Room. This episode builds the document-indexing pipeline in RAG Document Lab.

[Watch Episode 4](https://www.youtube.com/watch?v=5X2zXK2r4i4) · [PDF chunking and Room indexing source code](4-how-to-chunk-pdfs-for-rag-on-android-without-losing-context)

### 5. Build Hybrid Search for Android RAG: BM25 + Semantic Search

Search the saved PDF chunks with semantic search and BM25, then combine their rankings with Reciprocal Rank Fusion. Compare all three modes and inspect the source passages each one retrieves.

[Watch Episode 5](https://www.youtube.com/watch?v=sWuaFEzDwY0) · [BM25 and hybrid search source code](5-build-hybrid-search-for-rag-on-android-with-bm25)

## Run the Android sample projects

Clone the repository:

```sh
git clone https://github.com/probelalkhan/on-device-rag-android.git
cd on-device-rag-android
```

Open the Android project for the episode you are following directly in Android Studio. The repository contains separate projects, so there is no single root Android build.

| Episode | Android project to open | Starting point |
| --- | --- | --- |
| 1 | No Android project | Slides and pipeline overview |
| 2 | [`ondevice-llm-android`](2-can-you-run-gemma-4-directly-on-android/ondevice-llm-android) | Completed Gemma chat app; `starter-project` is available to follow along |
| 3 | [`semantic-search-android`](3-build-semantic-search-on-android-with-embeddinggemma/semantic-search-android) | Standalone semantic search demo |
| 4 | [`rag-document-lab`](4-how-to-chunk-pdfs-for-rag-on-android-without-losing-context/rag-document-lab) | Completed PDF indexing app; `starter-project` is available to follow along |
| 5 | [`rag-document-lab`](5-build-hybrid-search-for-rag-on-android-with-bm25/rag-document-lab) | Extends Episode 4 with semantic, BM25, and hybrid search |

### Set up Gemma 4 and EmbeddingGemma

- **Episode 2:** Follow its README to configure a Hugging Face token in the project's `local.properties` and download Gemma. Accept the model terms if required. Keep the token out of Git.
- **Episodes 3 through 5:** Add the EmbeddingGemma MediaPipe bundle as `app/src/main/assets/embedding_gemma.task` inside the chosen Android project. The [Episode 3 download instructions](3-build-semantic-search-on-android-with-embeddinggemma#download-embeddinggemma) explain how to get it. Large model files are excluded from Git.

Check each episode's README and Gradle configuration for its build requirements. Episode 2 sets a minimum of Android 13 (API 33); Episodes 3 through 5 set Android 8.0 (API 26). Model compatibility and performance also depend on the device hardware and runtime.

The PDF demos work with selectable text. Scanned PDFs need OCR, which these episodes do not implement.

## Who this course is for

This course is for Android developers who know Kotlin, coroutines, and local storage. No machine learning background is required. The focus is on the AI pipeline and the engineering decisions behind it, with companion code for the Android UI.

## What comes next

The remaining course topics include preparing context for Gemma, answers with citations, evaluation, device performance, and model delivery. Later episode folders may contain work in progress. The five episodes listed above are the published lessons.

These projects are learning examples. Test retrieval quality and model behavior on your target devices before adapting the code for a production app.

## About the instructor

Created by [Belal Khan](https://github.com/probelalkhan), a Google Developer Expert for Android and the creator of [Simplified Coding](https://simplifiedcoding.net/).
