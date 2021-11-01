All of the tools installed as part of [PCAP-core](https://github.com/cancerit/PCAP-core) are available for direct use:

```
export CGPMAP_VER=X.X.X
docker pull quay.io/wtsicgp/dockstore-cgpmap:$CGPMAP_VER
# interactive session
docker --rm -ti [--volume ...] quay.io/wtsicgp/dockstore-cgpmap:$CGPMAP_VER bash
```