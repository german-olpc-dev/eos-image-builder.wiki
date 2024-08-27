Welcome to the eos-image-builder wiki!

* Create the custom image using eos6.0 relase and personality.

`
sudo ./eos-image-builder --personality pt_olpc_timor --use-production-ostree eos6.0
`

* Create the USB installer

`
sudo ./dev-eos-write-installer.sh -l -o /var/cache/eos-image-builder/tmp/out/eoscustom-eos6.0-amd64-amd64.240712-142538.pt_olpc_timor.img.gz /dev/sda
`


* Workaround to create the image (https://github.com/endlessm/eos-meta/pull/799)
1. Copy `eoscustom-eos5.1-amd64-amd64.240418-181930.es_HN_fzt_roatan.img.gz.sha256` as `eoscustom-eos5.1-amd64-amd64.240418-181930.es_HN_fzt_roatan.img.gz.asc`
2. Run eos-write-installer just as before
3. After it has written the USB drive, mount the "eosimages" partition on the drive and rename `eoscustom-eos5.1-amd64-amd64.240418-181930.es_HN_fzt_roatan.img.gz.asc` on that partition back to `eoscustom-eos5.1-amd64-amd64.240418-181930.es_HN_fzt_roatan.img.gz.sha256`