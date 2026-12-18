# ros2_airlock: source offer and licences

ros2_airlock is proprietary software of Husarion S.A. Its images, Debian packages and the static `airlock_api` are delivered to customers with access. They contain open-source components, each under its own licence. This public repository holds what those licences ask Husarion to make available: the written offer for the source code of the copyleft components, the licence inventory of every release, the licence texts, and the sources Husarion has archived. It holds no ros2_airlock code.

## Written offer for source code

Husarion S.A. offers to any third party a complete machine-readable copy of the corresponding source code of every component under the GPL, the LGPL, the EPL, the MPL or a similar copyleft licence that a ros2_airlock release contains, at the exact versions that release's licence inventory names, on a medium customarily used for software interchange, for no more than the cost of performing the distribution. To ask for it, write to security@husarion.com and name the release and the image or file. The offer for each release is valid for three years from its release date, or for as long as Husarion supports that release, whichever is longer; each release's directory below states its date and carries its offer (`SOURCE-OFFER`).

## Where the sources are

- A Debian package of Ubuntu's archive: by its source package name and version on Launchpad (`https://launchpad.net/ubuntu/+source/<source>/<version>`), which keeps every published version.
- A ROS package (`ros-<distro>-*`): the [`source-offer` release](https://github.com/husarion/ros2-airlock-oss/releases/tag/source-offer) of this repository archives each source the ROS archive no longer carries, listed with its sha256 in [`source-offer.sha256`](source-offer.sha256).
- Anything else, or a copy on a physical medium: write to security@husarion.com.

Every image also carries its attributions, licence texts, inventory and offer under `/usr/share/doc/ros2_airlock/`, and every deb its attributions as `/usr/share/doc/ros-<distro>-ros2-airlock/copyright`. The licence texts the inventories name, other than a Debian package's own `copyright` file, are under [`licenses/`](licenses/).

## Config schema

[`schema/airlock.schema.json`](schema/airlock.schema.json) is the newest release's JSON Schema of a half's config file, the URL every config's `# yaml-language-server: $schema=` line names: `https://raw.githubusercontent.com/husarion/ros2-airlock-oss/main/schema/airlock.schema.json`. The refusal file's, the readiness profile's and the audit record's schemas are beside it.

## Security

[`SECURITY.md`](SECURITY.md) is the security policy: report a vulnerability to security@husarion.com.

## Releases

| Release | Released | Inventories |
| -- | -- | -- |
| [1.33.1](v1.33.1/) | 2026-12-18 | 8 |
| [1.33.0](v1.33.0/) | 2026-12-15 | 8 |
