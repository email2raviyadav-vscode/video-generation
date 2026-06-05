import streamlit as st
from youtube_transcript_api import YouTubeTranscriptApi
from openai import OpenAI
from dotenv import load_dotenv
import os
import re

load_dotenv()

client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

def extract_video_id(url):
    patterns = [
        r"shorts/([a-zA-Z0-9_-]+)",
        r"watch\?v=([a-zA-Z0-9_-]+)"
    ]

    for p in patterns:
        match = re.search(p, url)
        if match:
            return match.group(1)

    return None

def get_transcript(video_id):
    try:
        transcript = YouTubeTranscriptApi.get_transcript(video_id)

        text = " ".join(
            [item["text"] for item in transcript]
        )

        return text

    except Exception as e:
        return f"Transcript Error: {str(e)}"

def generate_script(transcript):

    prompt = f"""
Analyze this YouTube Short transcript and create:

TOTAL LENGTH:
50 seconds

STRUCTURE:
5 scenes
10 sec each

Language:
Hindi/Hinglish in Latin script

Character:
10-year-old girl
Food Detective series

Scene Rules:
Scene 1 and Scene 5 girl visible.
Scene 2,3,4 no girl visible.

Background:
Same bright colorful science lab.

For each scene provide:

Character Appearance
Background
Scene Prompt
Voiceover

Transcript:
{transcript}
"""

    response = client.chat.completions.create(
        model="gpt-5",
        messages=[
            {
                "role":"user",
                "content":prompt
            }
        ]
    )

    return response.choices[0].message.content

st.title("Food Detective Script Generator")

url = st.text_input(
    "Paste YouTube Shorts URL"
)

if st.button("Generate Script"):

    video_id = extract_video_id(url)

    if not video_id:
        st.error("Invalid URL")
    else:

        transcript = get_transcript(video_id)

        if transcript.startswith("Transcript Error"):
            st.error(transcript)

        else:

            script = generate_script(transcript)

            st.success("Done")

            st.text_area(
                "Generated Script",
                script,
                height=800
            )
