import re
from collections import Counter

def analyze_text(text):
    words = re.findall(r"\b[\w'-]+\b", text.lower())
    sentences = re.findall(r"[.!?]+", text)

    print("\n--- Text Analysis ---")
    print(f"Characters: {len(text)}")
    print(f"Characters (without spaces): {len(text.replace(' ', ''))}")
    print(f"Words: {len(words)}")
    print(f"Sentences: {len(sentences)}")
    print(f"Unique words: {len(set(words))}")

    print("\nMost common words:")
    for word, count in Counter(words).most_common(5):
        print(f"{word}: {count}")

def main():
    print("=== Python Text Analyzer ===")
    print("Enter your text below.")
    print("Type END on a new line to analyze it.\n")

    lines = []

    while True:
        line = input()
        if line.strip().upper() == "END":
            break
        lines.append(line)

    text = "\n".join(lines)

    if not text.strip():
        print("No text entered!")
        return

    analyze_text(text)

if __name__ == "__main__":
    main()
