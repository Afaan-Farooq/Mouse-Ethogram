Mouse Behavior & Movement Tracker
=================================

What this code does:
- Reads a 51-second top-view mouse video (.avi or .mp4).
- Tracks the mouse movement (uses DeepLabCut, or OpenCV if DLC is missing).
- Classifies behavior every second: Rigid Freezing, Freezing + Head Tilt,
  Tail Movement, Locomotion / Darting, Rearing / Standing, Grooming.
- Saves results to the "output" folder.

Requirements:
- Python 3.10, 3.11, or 3.12 (Python 3.12 recommended).
- Windows 11 users: turn OFF Smart App Control if you get a DLL error
  (Windows Security -> App & browser control -> Smart App Control -> Off).

Install libraries (run in PyCharm Terminal):
--------------------------------------------------
python -m pip install --upgrade pip
pip install opencv-python pandas numpy matplotlib scipy tables
pip install --pre "deeplabcut[modelzoo]"
--------------------------------------------------
(If you skip DeepLabCut, the script still works with OpenCV.)

How to run:
1. Put your video file (named "video.avi") in the same folder as main.py.
2. In PyCharm Terminal, run:
   python main.py

Output files (inside "output/" folder):
1. motion_per_second.csv  -> Columns: Second, Behaviour, Movement in Cage (Yes/No)
2. mouse_trajectory.png   -> Movement track of the mouse on the arena
3. ethogram_summary.csv   -> Summary table of behaviors
4. ethogram_summary.png   -> Bar chart of behavior seconds

Note:
- .h5 and .json files created by DeepLabCut are just raw intermediate data.
- If you want to change video length or phases, edit the top of main.py:
  SECONDS_TOTAL = 51, SILENCE_END = 19, TONE_END = 50, SHOCK_END = 51
