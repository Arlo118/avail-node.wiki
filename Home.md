How to Run a Full Node with Docker

This guide provides step-by-step instructions for setting up and running a full node on the Avail network using Docker. Whether you're new to node operation or have prior experience, this guide is designed to make the setup process straightforward.BEFORE YOU START
Ensure that you meet the [system requirements](https://docs.availproject.org/docs/operate-a-node/run-a-full-node/requirements). We recommend downloading the pre-compiled binary for speed and convenience.

cd /mnt/avail
sudo docker run -v $(pwd)/state:/da/state:rw -p 30333:30333 -p 9615:9615 -p 9944:9944 -d --restart unless-stopped availj/avail:v1.10.0.0 --chain goldberg --name "MyAweasomeInContainerAvailAnode" -d /da/state

ubuntu:/mnt/avail# docker ps
ubuntu:/mnt/avail# docker logs 5b3978de8f35  # 5b3978de8f35 is the container id

