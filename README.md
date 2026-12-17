<img src="images/csse417_banner.svg" width="900" alt="CSSE 417: Designing and Building AI Systems, Rose-Hulman, Dr. Fisher">

## Quick Links

- 📜 [Syllabus](https://moodle.rose-hulman.edu/mod/book/view.php?id=5766744) (on Moodle)
- ⚙️ **Setup**
  - <img src="images/claude_spark.svg" width="16" alt="Claude"> Claude: [Claude Pro setup](Guides/Claude_Pro_Setup.md)
  - <img src="images/github_mark.svg" width="16" alt="GitHub"> GitHub setup: [join the course org](Guides/GitHub_Org_Setup.md)
    - Workflow: [make a new repo](Guides/GitHub_New_Repo.md) · [GitHub MCP](Guides/GitHub_MCP_Setup.md) · [PR workflow](Guides/GitHub_PR_Workflow.md)
  - 🎙️ Whisper: [Whisper setup](Guides/Whisper_Setup.md)
- 🛠️ [Labs](Labs/)
  - [Lab 0: Git Workflow](Labs/Lab_0_Git_Workflow.md)
  - [Lab 1: Search Podcast Transcripts](Labs/Lab_1_Search_Podcast_Transcripts.md)
  - [Lab 2: Search Your Own Corpus](Labs/Lab_2_Search_Your_Own_Corpus.md)
- 🗂️ [Larger assignments](LargerAssignments/)
  - 🏆 [Chunk and Rank Challenge](LargerAssignments/ChunkAndRankChallenge.md)
  - 🏗️ [Self-selected team project](LargerAssignments/SelfSelectedTeamProject.md)
  - 🎤 [Friday lecture](LargerAssignments/FridayLecture.md)
- 🎞️ [Lecture slides](Slides/)

## Calendar

| Day | Date | Content |
|:---:|:---:|---|
| **Week 1** | | |
| 1 | Monday<br>Nov 30 | • Course introduction<br>• Introduce Lab 1: Search Podcast Transcripts<br>• 🎞️ [Course intro slides](Slides/Day01_Course_Intro.md)<br>• [Lab 1 instructions](Labs/Lab_1_Search_Podcast_Transcripts.md) |
| 2 | Tuesday<br>Dec 1 | • Git workflow for the course<br>• 📌 **Assign:** [Lab 0: Git Workflow](Labs/Lab_0_Git_Workflow.md)<br>• ⏰ **Due:** [Claude Pro setup](Guides/Claude_Pro_Setup.md) |
| 3 | Thursday<br>Dec 3 | • Finish [Lab 0](Labs/Lab_0_Git_Workflow.md) in class<br>• Start Lab 1: initialize your `CLAUDE.md` (give Claude the big picture and small goals)<br>• 📌 **Assign:** [Lab 1: Search Podcast Transcripts](Labs/Lab_1_Search_Podcast_Transcripts.md) |
| 4 | Friday<br>Dec 4 | • Lab 1 planning<br>• Discuss [Friday Lectures](LargerAssignments/FridayLecture.md)<br>• 🎞️ [Phase 0 slides](Slides/P1_Podcast_Search/Phase_0_Chunking_and_Vector_Search.md)<br>• ⏰ **Due:** [Lab 0: Git Workflow](Labs/Lab_0_Git_Workflow.md) |
| **Week 2** | | |
| 5 | Monday<br>Dec 7 | • Pick your podcasts: write `podcasts.json`<br>• 🔗 [Find My Feed](https://rss.com/tools/find-my-feed/): look up a podcast's RSS feed URL<br>• `s1_discover`, part 1: `fetch_feeds()` saves each RSS feed as `feed.xml`<br>• 🎞️ [Phase 0 slides](Slides/P1_Podcast_Search/Phase_0_Chunking_and_Vector_Search.md)<br>• Be thinking about [Lab 2](Labs/Lab_2_Search_Your_Own_Corpus.md) |
| 6 | Tuesday<br>Dec 8 | • `s1_discover`, part 2: `parse_feeds()` turns each `feed.xml` into `show.json` and `episodes.json` |
| 7 | Thursday<br>Dec 10 | • PR Practice: review and merge the `s1_discover` PR<br>• Whisper: model options, and the settings we use |
| 8 | Friday<br>Dec 11 | • `s2_download`: get each episode's VTT or audio<br>• Long runs: keep the computer awake (`caffeinate -i`)<br>• Install `faster-whisper` (here or Monday) |
| **Week 3** | | |
| 9 | Monday<br>Dec 14 | • Install Whisper and check it works: [Whisper setup guide](Guides/Whisper_Setup.md)<br>• `s3_transcribe`: run Whisper |
| 10 | Tuesday<br>Dec 15 | • How embeddings work<br>• Chunking and vector search<br>• 🎞️ [Chunking and vector search slides](Slides/P1_Podcast_Search/Phase_0_Chunking_and_Vector_Search.md) |
| 11 | Thursday<br>Dec 17 | 🗣️ **No physical class, don't come:** there will be an asynchronous learning activity for the [Chunk and Rank Challenge](LargerAssignments/ChunkAndRankChallenge.md) instead<br>• 🎥 [Chunk and Embed lecture video](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b99997d9-11bb-4e52-b120-b5220129f56c)<br>• 🎞️ [Chunk and Embed slides](https://docs.google.com/presentation/d/11RCdqMg1BcFX2RiS_Bcpv1varokYkpuy_jZbxyg2WWw/edit?usp=sharing) |
| 12 | Friday<br>Dec 18 | 🗣️ **No physical class, don't come:** there will be an asynchronous learning activity for the [Chunk and Rank Challenge](LargerAssignments/ChunkAndRankChallenge.md) instead<br>• 📋 [Day 12 instructions: judge your gold-standard question](DailyInstructions/Day12_GoldStandardAssignment.md)<br>• 🎥 [Create your personal Gold Standard answers](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=7b071a93-01e3-47d9-bbbb-b523011d047e) |
| 🎄 **Holiday Break** | | *No class Dec 21 – Jan 1. Classes resume Monday Jan 4.* |
| **Week 4** | | |
| 13 | Monday<br>Jan 4 | • ⏰ **Due:** your personal Gold Standard answers for the [Chunk and Rank Challenge](LargerAssignments/ChunkAndRankChallenge.md) ([Day 12 instructions](DailyInstructions/Day12_GoldStandardAssignment.md)) |
| 14 | Tuesday<br>Jan 5 | |
| 15 | Thursday<br>Jan 7 | • 🎞️ [Data: Laptop vs Cloud slides](Slides/P1_Podcast_Search/Data_Laptop_vs_Cloud.md) |
| 16 | Friday<br>Jan 8 | |
| **Week 5** | | |
| 17 | Monday<br>Jan 11 | |
| 18 | Tuesday<br>Jan 12 | |
| 19 | Thursday<br>Jan 14 | • [Chunk and Rank Challenge](LargerAssignments/ChunkAndRankChallenge.md) presentations: each team presents its work *(placeholder date)* |
| 20 | Friday<br>Jan 15 | |
| **Week 6** | | |
| | Monday<br>Jan 18 | 🕊️ *No class: Martin Luther King, Jr. Day* |
| 21 | Tuesday<br>Jan 19 | |
| 22 | Thursday<br>Jan 21 | |
| 23 | Friday<br>Jan 22 | |
| **Week 7** | | |
| 24 | Monday<br>Jan 25 | |
| 25 | Tuesday<br>Jan 26 | |
| 26 | Thursday<br>Jan 28 | |
| 27 | Friday<br>Jan 29 | |
| **Week 8** | | |
| 28 | Monday<br>Feb 1 | |
| 29 | Tuesday<br>Feb 2 | |
| 30 | Thursday<br>Feb 4 | |
| 31 | Friday<br>Feb 5<br>*Last day to drop (W)* | |
| **Week 9** | | |
| 32 | Monday<br>Feb 8 | |
| 33 | Tuesday<br>Feb 9 | |
| 34 | Thursday<br>Feb 11 | |
| 35 | Friday<br>Feb 12 | |
| **Week 10** | | |
| 36 | Monday<br>Feb 15 | |
| 37 | Tuesday<br>Feb 16 | |
| 38 | Thursday<br>Feb 18 | |
| 39 | Friday<br>Feb 19 | |
| 🎓 **Finals Week** | Feb 22–25 | *Final exam period* |
