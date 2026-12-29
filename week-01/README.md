# Week 01 — Weekly Task

## What I did

First I installed tree and checked that it works.
```
sudo apt install tree
tree --version
```

Then I made the workspace folder and went inside it.
```
mkdir ros2_workspace/
cd ros2_workspace/
```

I made the three folders and used ls to see them.
```
mkdir src/
mkdir logs/
mkdir config
ls
```

I made README.md with touch, wrote in it with nano, and printed it with cat.
```
touch README.md
nano README.md
cat README.md
```

I did the same for setup_notes.txt inside config.
```
cd config
touch setup_notes.txt
nano setup_notes.txt
cat setup_notes.txt
```

I went back home and showed the folder tree.
```
cd
tree ~/ros2_workspace/
```

I saved the tree into a text file and checked it.
```
tree ~/ros2_workspace > ~/workspace_structure.txt
cat ~/workspace_structure.txt
```

Last, I made a screenshots folder and copied my screenshot into it.
```
mkdir screenshots
cd screenshots
ls
cp ~/Pictures/Screenshots/*23-32-24.png tree-output.png
ls
```

## Tree output
```
/home/layth-alderi/ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

4 directories, 2 files
```
[workspace_structure.txt](workspace_structure.txt)

## README.md
```
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```

## setup_notes.txt
```
Configuration files will be placed here.
```

## Screenshot
![tree output](screenshots/tree-output.png)

## Checklist
- [X] The tree shows all folders and files
- [X] README.md is correct
- [X] setup_notes.txt is correct
- [X] workspace_structure.txt has the same tree
- [X] The screenshot shows the command and output
- [X] My repository is public and week-01 has all files
- [X] The main README is done
- [X] Everything opens without signing in
- [X] No private information
- [X] I submitted the link before the deadline
