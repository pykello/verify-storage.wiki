Welcome to the verify-storage wiki!

```
> st1 = Prog::Vm::Nexus.assemble(
    key, p.id, name: "vm1", size: "standard-8",
    location_id: Location::HETZNER_FSN1_ID,
    boot_image: "github-ubuntu-2404",
    storage_volumes: [{}, { size_gib: 100 }],
    enable_ip4: true)
> st2 = Prog::Vm::Nexus.assemble(
    key, p.id, name: "vm2", size: "standard-8",
    location_id: Location::HETZNER_FSN1_ID,
    boot_image: "github-ubuntu-2404",
    storage_volumes: [{}, { size_gib: 100 }],
    enable_ip4: true)
```

```
wget https://github.com/pykello/verify-storage/releases/download/v1.0/verify-storage.tar.gz
tar xzf verify-storage.tar.gz
```

```
$ mkdir out
$ time ./create --threads 32 --min-size 1k --max-size 16k --dir out --threshold 20G

$ sudo sync
$ echo 3 | sudo tee /proc/sys/vm/drop_caches  

$ time ./verify --threads 32 --dir out > ./verify.out
Summary: ok=2457908, mismatch=9528, badname=0, error=0
Error: verification failed for 9528 file(s)
```

```
ubi@vmm2p0hx:~$ grep MISMATCH verify.out | head
MISMATCH  ../out/18-45428-f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a  (expected from name: f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a)
MISMATCH  ../out/27-38248-ea43046f6356482361b86966120bccf581c52049c853989b7f59b3c4388c3ca1  (expected from name: ea43046f6356482361b86966120bccf581c52049c853989b7f59b3c4388c3ca1)
MISMATCH  ../out/14-50291-5beffda18165014f47f5418e5361eeaeb016b576cd4de0f01b07992fc2d7a67f  (expected from name: 5beffda18165014f47f5418e5361eeaeb016b576cd4de0f01b07992fc2d7a67f)
MISMATCH  ../out/7-67271-6da4e2303ac0377584a028320ab17bc51ec0c10990963333c63202100f540fb2  (expected from name: 6da4e2303ac0377584a028320ab17bc51ec0c10990963333c63202100f540fb2)
MISMATCH  ../out/20-40569-4f57126b99f252016f60e70ae89ef5bf8a14ff5b5f1d6e4be3f346f6b0a6fef1  (expected from name: 4f57126b99f252016f60e70ae89ef5bf8a14ff5b5f1d6e4be3f346f6b0a6fef1)
MISMATCH  ../out/24-24480-8ef93444203cb18e7713b934b03b230628cc33079f4b945e581a2a7a1ec46451  (expected from name: 8ef93444203cb18e7713b934b03b230628cc33079f4b945e581a2a7a1ec46451)
MISMATCH  ../out/18-61702-a3da935cf2d1a5f1b4f3c01815c5db5e25e24490c65ca417faaec2c47269f781  (expected from name: a3da935cf2d1a5f1b4f3c01815c5db5e25e24490c65ca417faaec2c47269f781)
MISMATCH  ../out/11-4257-305c4750dcb78cda2c4fc63a4899c29f83c48f62f9a36bbbfb9b43568d68c8cb  (expected from name: 305c4750dcb78cda2c4fc63a4899c29f83c48f62f9a36bbbfb9b43568d68c8cb)
MISMATCH  ../out/4-32791-f8a3fec73d9ff2af8969e86c7cedc31aca4ec8e3b4829fe86202f9e8f19b4489  (expected from name: f8a3fec73d9ff2af8969e86c7cedc31aca4ec8e3b4829fe86202f9e8f19b4489)
MISMATCH  ../out/5-42558-5772db7316baf6d77be22e529877f8918f09ac5ddc2d2a0391156ad851800d0e  (expected from name: 5772db7316baf6d77be22e529877f8918f09ac5ddc2d2a0391156ad851800d0e)
```

```
ubi@vmm2p0hx:~$ hexdump out/18-45428-f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a
0000000 0000 0000 0000 0000 0000 0000 0000 0000
*
0002850
```

```
ubi@vmm2p0hx:~$ F=out/18-45428-f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a
ubi@vmm2p0hx:~$ filefrag -v $F
Filesystem type is: ef53
File size of out/18-45428-f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a is 10320 (3 blocks of 4096 bytes)
 ext:     logical_offset:        physical_offset: length:   expected: flags:
   0:        0..       2:   19110454..  19110456:      3:             last,eof
out/18-45428-f0df10e7d67a25b6c8c47914bcac25776b4628332945aaa6a71a496c6505e18a: 1 extent found

```

```
[root@vh... ~]# grep "vhost-backend.845632.* Enqueueing" /var/log/syslog | awk '{print $(NF-2)}' | sort | uniq -d
10087
11590
11881
11923
11960
11993
...
```

```
[root@vh... ~#] grep "vhost-backend.845632.*76543" /var/log/syslog
2025-09-24T20:55:44.620025+00:00  ...::stripe_fetcher Enqueueing stripe 76543 for fetch
2025-09-24T20:55:44.620915+00:00  ...::stripe_fetcher Stripe 76543 write completed, flushing...
2025-09-24T20:55:44.620956+00:00  ...::stripe_fetcher Fetch completed for stripe 76543, success=true
2025-09-24T20:55:44.620984+00:00  ...::metadata_flusher Writing request: stripe 76543, kind SetFetched, header 1, sector: 150
2025-09-24T20:55:44.624591+00:00  ...::stripe_fetcher Enqueueing stripe 76543 for fetch
2025-09-24T20:55:44.624743+00:00  ...::metadata_flusher Stripe 76543 metadata updated with header 1
2025-09-24T20:55:44.625616+00:00  ...::stripe_fetcher Stripe 76543 write completed, flushing...
2025-09-24T20:55:44.625646+00:00  ...::stripe_fetcher Fetch completed for stripe 76543, success=true
2025-09-24T20:55:44.625674+00:00  ...::metadata_flusher Writing request: stripe 76543, kind SetFetched, header 1, sector: 150
2025-09-24T20:55:44.625720+00:00  ...::metadata_flusher Stripe 76543 metadata updated with header 1
```
