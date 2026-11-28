# RAG Notes

Retrieval augmented generation grounds language model answers in your own documents.

## Loading

Document loaders read files such as PDF, TXT and CSV into Document objects. Each Document has page_content and metadata.

## Splitting

Text splitters cut long documents into chunks. The chunk size and chunk overlap decide retrieval quality. A small overlap keeps sentences that sit on a boundary from losing their context.

### Overlap

Overlap repeats the end of one chunk at the start of the next chunk, so no idea is cut in half.

## Embedding

Embeddings turn chunks into vectors. Similar meanings give nearby vectors.

## Retrieval

A retriever finds the chunks closest to the question. MMR adds diversity to the results.

## Generation

The language model reads the retrieved chunks and writes the final answer with sources.
# RAG Notes

Retrieval augmented generation grounds language model answers in your own documents.

## Loading

Document loaders read files such as PDF, TXT and CSV into Document objects. Each Document has page_content and metadata.

## Splitting

Text splitters cut long documents into chunks. The chunk size and chunk overlap decide retrieval quality. A small overlap keeps sentences that sit on a boundary from losing their context.

### Overlap

Overlap repeats the end of one chunk at the start of the next chunk, so no idea is cut in half.

## Embedding

Embeddings turn chunks into vectors. Similar meanings give nearby vectors.

## Retrieval

A retriever finds the chunks closest to the question. MMR adds diversity to the results.

## Generation

The language model reads the retrieved chunks and writes the final answer with sources.
# RAG Notes

Retrieval augmented generation grounds language model answers in your own documents.

## Loading

Document loaders read files such as PDF, TXT and CSV into Document objects. Each Document has page_content and metadata.

## Splitting

Text splitters cut long documents into chunks. The chunk size and chunk overlap decide retrieval quality. A small overlap keeps sentences that sit on a boundary from losing their context.

### Overlap

Overlap repeats the end of one chunk at the start of the next chunk, so no idea is cut in half.

## Embedding

Embeddings turn chunks into vectors. Similar meanings give nearby vectors.

## Retrieval

A retriever finds the chunks closest to the question. MMR adds diversity to the results.

## Generation

The language model reads the retrieved chunks and writes the final answer with sources.
