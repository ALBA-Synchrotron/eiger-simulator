Example dataset

Decompress the image_dataset.tar.gz file

The dataset includes two AI generated .h5 files, one master file, and one data file with 4 images with multiple spots over a background

To use the dataset copy those two files into a folder and start the simulator pointing to the master file. For instance, copy both files to /tmp and start the simulator from your environment with the following command:

eiger-simulator --host=127.0.0.1 --dataset=/tmp/photon_like_10000spots_master.h5 --max-memory=1_000_000_000 --default-compression='lz4'

Each time that an acquisition is requested to the simulator, one of the images is transfered via ZeroMQ to the client, if more than 4 images are requested, the simulator sends another time the same ones.

You can inspect those .h5 files with a hdf5 file viewer, for instance Silx

