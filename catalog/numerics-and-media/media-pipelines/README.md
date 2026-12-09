# Multimedia pipeline elements (GStreamer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** GStreamer's stock C elements (udpsrc, queue, proxysrc), each running its own streaming thread.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**gst-plugin-threadshare (thread-sharing GStreamer elements)**](gitlab-freedesktop-org-gstreamer-gst-plugins-rs-threadshare.md) | Drop-in thread-sharing replacements for GStreamer sources, queues and proxies (ts-udpsrc and friends); in 2018 ts-udpsrc used about a third of udpsrc's CPU for 1000-2000 UDP streams. | C | 🟡 Holds up in part |
