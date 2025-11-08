### Install Ubuntu VM
### Setup CDC-ACM support for SO-100 serial devices
```sh
sudo apt install linux-modules-extra-$(uname -r)
```

### Check that arm controllers are detected in `/dev`:
```sh
user@ubuntu-lerobot-vm:~$ ls -la /dev/*ACM*
crw-rw---- 1 root dialout 166, 0 Nov  8 18:30 /dev/ttyACM0
crw-rw---- 1 root dialout 166, 1 Nov  8 18:29 /dev/ttyACM1
```

### Install docker

Follow instructions:

https://docs.docker.com/engine/install/ubuntu/

https://docs.docker.com/engine/install/linux-postinstall/

### Clone LeRobot
```sh
git clone https://github.com/huggingface/lerobot
```

### Build docker image
```sh
cd lerobot
docker build -f docker/Dockerfile.user -t lerobot-user .
```

### Run docker as privileged + root for `/dev/ttyACM*` access
```sh
docker run --user root --privileged -it lerobot-user bash
```

### Run calibration and teleop
Change device names as necessary:
```
python3 ./src/lerobot/scripts/lerobot_teleoperate.py \
  --teleop.type=so100_leader --teleop.port=/dev/ttyACM0 --teleop.id=my_leader_arm \
  --robot.type=so100_follower --robot.port=/dev/ttyACM1 --robot.id=my_folower_arm
```
