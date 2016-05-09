nova show mongodb-native|grep OS-EXT-SRV-ATTR:host

nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c8m8 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet4 kube-master
