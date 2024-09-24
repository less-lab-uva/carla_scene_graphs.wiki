A full guide how to set everything up can be found [here](https://leaderboard.carla.org/get_started). However, here is a quick guide to get you started.

Create a conda environment by executing:
```bash
conda env create -f environment.yml --prefix .carlasg
conda activate .carlasg/
```

Download [CARLA leaderboard release](https://leaderboard-public-contents.s3.us-west-2.amazonaws.com/CARLA_Leaderboard_2.0.tar.xz), and [ScenarioLogs](https://leaderboard-logs.s3.us-west-2.amazonaws.com/ScenarioLogs.zip), you can do it by executing:

```bash
mkdir leaderboard2
wget https://leaderboard-public-contents.s3.us-west-2.amazonaws.com/CARLA_Leaderboard_2.0.tar.xz -P leaderboard2/
wget https://leaderboard-logs.s3.us-west-2.amazonaws.com/ScenarioLogs.zip -P leaderboard2/
cd leaderboard2/
tar -xvf CARLA_Leaderboard_2.0.tar.xz
unzip ScenarioLogs.zip
mv ScenarioLogs ScenarioLogs_rm
mv ScenarioLogs_rm/ScenarioLogs/ ScenarioLogs
rm -rf ScenarioLogs_rm/
```

