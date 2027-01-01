# Changelog

## 7.3.0 - 2027-01-01

### ✨ New features

- Read the tunnel token from a file in the app config folder [@brenner-tobias](https://github.com/brenner-tobias) ([#1168](https://github.com/homeassistant-apps/app-cloudflared/pull/1168))

### 🐛 Bug fixes

- fix: recover when the local tunnel was deleted in Cloudflare [@brenner-tobias](https://github.com/brenner-tobias) ([#1173](https://github.com/homeassistant-apps/app-cloudflared/pull/1173))

### ⬆️ Dependency updates

- ⬆️ Update creyD/prettier_action action to v4.7.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1172](https://github.com/homeassistant-apps/app-cloudflared/pull/1172))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1175](https://github.com/homeassistant-apps/app-cloudflared/pull/1175))

## 7.2.0 - 2026-12-24

### ✨ New features

- feat: add a health check so the watchdog restarts a disconnected tunnel [@brenner-tobias](https://github.com/brenner-tobias) ([#1148](https://github.com/homeassistant-apps/app-cloudflared/pull/1148))
- cloudflared: support Home Assistant secrets for tunnel tokens [@brenner-tobias](https://github.com/brenner-tobias) ([#1167](https://github.com/homeassistant-apps/app-cloudflared/pull/1167))

### 🐛 Bug fixes

- fix: keep tunnel credentials out of startup logs [@brenner-bot](https://github.com/brenner-bot) ([#1132](https://github.com/homeassistant-apps/app-cloudflared/pull/1132))
- fix: preserve spaces in cloudflared run parameters [@brenner-bot](https://github.com/brenner-bot) ([#1134](https://github.com/homeassistant-apps/app-cloudflared/pull/1134))
- fix: skip backoff after the final Cloudflare API attempt [@brenner-tobias](https://github.com/brenner-tobias) ([#1138](https://github.com/homeassistant-apps/app-cloudflared/pull/1138))
- fix: wait for DNS before connecting to Cloudflare [@brenner-tobias](https://github.com/brenner-tobias) ([#1147](https://github.com/homeassistant-apps/app-cloudflared/pull/1147))
- fix: recover missing local tunnel credentials [@brenner-tobias](https://github.com/brenner-tobias) ([#1152](https://github.com/homeassistant-apps/app-cloudflared/pull/1152))
- fix: report Cloudflare login failures clearly [@brenner-tobias](https://github.com/brenner-tobias) ([#1153](https://github.com/homeassistant-apps/app-cloudflared/pull/1153))
- Accept trusted proxy ranges that contain the app networks [@brenner-tobias](https://github.com/brenner-tobias) ([#1161](https://github.com/homeassistant-apps/app-cloudflared/pull/1161))
- Recover a tunnel created by a failed create attempt [@brenner-tobias](https://github.com/brenner-tobias) ([#1162](https://github.com/homeassistant-apps/app-cloudflared/pull/1162))
- Reject duplicate route hostnames [@brenner-tobias](https://github.com/brenner-tobias) ([#1163](https://github.com/homeassistant-apps/app-cloudflared/pull/1163))

### 🚀 Enhancements

- refactor: isolate Home Assistant URL detection and define fallback behavior [@brenner-tobias](https://github.com/brenner-tobias) ([#1139](https://github.com/homeassistant-apps/app-cloudflared/pull/1139))
- refactor: build local ingress JSON using typed jq arguments [@brenner-tobias](https://github.com/brenner-tobias) ([#1140](https://github.com/homeassistant-apps/app-cloudflared/pull/1140))
- enhancement: warn about missing Home Assistant proxy settings [@brenner-tobias](https://github.com/brenner-tobias) ([#1151](https://github.com/homeassistant-apps/app-cloudflared/pull/1151))
- enhancement: list ignored routing options for remote tunnels [@brenner-tobias](https://github.com/brenner-tobias) ([#1154](https://github.com/homeassistant-apps/app-cloudflared/pull/1154))
- test: share shell test helpers [@brenner-tobias](https://github.com/brenner-tobias) ([#1159](https://github.com/homeassistant-apps/app-cloudflared/pull/1159))
- refactor: simplify startup scripts [@brenner-tobias](https://github.com/brenner-tobias) ([#1160](https://github.com/homeassistant-apps/app-cloudflared/pull/1160))

### 🧰 Maintenance

- fix: migrate the s6 user bundle to the supported directory [@brenner-tobias](https://github.com/brenner-tobias) ([#1146](https://github.com/homeassistant-apps/app-cloudflared/pull/1146))
- build: reuse the dependency layer when startup scripts change [@brenner-tobias](https://github.com/brenner-tobias) ([#1142](https://github.com/homeassistant-apps/app-cloudflared/pull/1142))
- ci: check formatting without writing and remove unused workflow wiring [@brenner-tobias](https://github.com/brenner-tobias) ([#1143](https://github.com/homeassistant-apps/app-cloudflared/pull/1143))
- ci: publish edge images only from the commit CI tested [@brenner-tobias](https://github.com/brenner-tobias) ([#1144](https://github.com/homeassistant-apps/app-cloudflared/pull/1144))
- ci: ShellCheck the health check script [@brenner-tobias](https://github.com/brenner-tobias) ([#1158](https://github.com/homeassistant-apps/app-cloudflared/pull/1158))
- Verify the cloudflared binary against pinned checksums [@brenner-tobias](https://github.com/brenner-tobias) ([#1164](https://github.com/homeassistant-apps/app-cloudflared/pull/1164))

### 📚 Documentation

- docs: clarify remote tunnel options and catch-all configuration [@brenner-tobias](https://github.com/brenner-tobias) ([#1141](https://github.com/homeassistant-apps/app-cloudflared/pull/1141))
- docs: add the IPv6 trusted proxy range [@brenner-tobias](https://github.com/brenner-tobias) ([#1145](https://github.com/homeassistant-apps/app-cloudflared/pull/1145))
- docs: fix typos, outdated names and option lists [@brenner-tobias](https://github.com/brenner-tobias) ([#1157](https://github.com/homeassistant-apps/app-cloudflared/pull/1157))
- Ask to remove secrets from issue reports [@brenner-tobias](https://github.com/brenner-tobias) ([#1165](https://github.com/homeassistant-apps/app-cloudflared/pull/1165))
- Link to the license instead of copying it [@brenner-tobias](https://github.com/brenner-tobias) ([#1166](https://github.com/homeassistant-apps/app-cloudflared/pull/1166))

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 @[renovate[bot]](https://github.com/apps/renovate) ([#1149](https://github.com/homeassistant-apps/app-cloudflared/pull/1149))

## 7.1.0 - 2026-12-17

### ✨ New features

- Allow --label in run_parameters [@martincortina](https://github.com/martincortina) ([#1127](https://github.com/homeassistant-apps/app-cloudflared/pull/1127))

### 🧰 Maintenance

- Use pull_request trigger for PR Labels workflow [@elcajon](https://github.com/elcajon) ([#1130](https://github.com/homeassistant-apps/app-cloudflared/pull/1130))
- test: isolate shell cases and make setup failures visible [@brenner-bot](https://github.com/brenner-bot) ([#1131](https://github.com/homeassistant-apps/app-cloudflared/pull/1131))

### 📚 Documentation

- test: isolate shell cases and make setup failures visible [@brenner-bot](https://github.com/brenner-bot) ([#1131](https://github.com/homeassistant-apps/app-cloudflared/pull/1131))

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1126](https://github.com/homeassistant-apps/app-cloudflared/pull/1126))
- ⬆️ Update cloudflared to v2026.12.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1129](https://github.com/homeassistant-apps/app-cloudflared/pull/1129))
- ⬆️ Update cloudflared to v2026.12.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1135](https://github.com/homeassistant-apps/app-cloudflared/pull/1135))
- ⬆️ Update cloudflared to v2026.12.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1136](https://github.com/homeassistant-apps/app-cloudflared/pull/1136))

## 7.0.23 - 2026-11-26

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.11.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1123](https://github.com/homeassistant-apps/app-cloudflared/pull/1123))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 @[renovate[bot]](https://github.com/apps/renovate) ([#1124](https://github.com/homeassistant-apps/app-cloudflared/pull/1124))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1125](https://github.com/homeassistant-apps/app-cloudflared/pull/1125))

## 7.0.22 - 2026-11-20

### ⬆️ Dependency updates

- ⬆️ Update docker/login-action action to v4.8.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1116](https://github.com/homeassistant-apps/app-cloudflared/pull/1116))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 @[renovate[bot]](https://github.com/apps/renovate) ([#1118](https://github.com/homeassistant-apps/app-cloudflared/pull/1118))
- ⬆️ Update cloudflared to v2026.11.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1120](https://github.com/homeassistant-apps/app-cloudflared/pull/1120))
- ⬆️ Update cloudflared to v2026.11.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1121](https://github.com/homeassistant-apps/app-cloudflared/pull/1121))

## 7.0.21 - 2026-11-02

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.10.5 @[renovate[bot]](https://github.com/apps/renovate) ([#1113](https://github.com/homeassistant-apps/app-cloudflared/pull/1113))
- ⬆️ Update cloudflared to v2026.10.6 @[renovate[bot]](https://github.com/apps/renovate) ([#1114](https://github.com/homeassistant-apps/app-cloudflared/pull/1114))
- ⬆️ Update cloudflared to v2026.10.7 @[renovate[bot]](https://github.com/apps/renovate) ([#1115](https://github.com/homeassistant-apps/app-cloudflared/pull/1115))

## 7.0.20 - 2026-10-27

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.9 @[renovate[bot]](https://github.com/apps/renovate) ([#1107](https://github.com/homeassistant-apps/app-cloudflared/pull/1107))
- ⬆️ Update docker/login-action action to v4.7.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1108](https://github.com/homeassistant-apps/app-cloudflared/pull/1108))
- ⬆️ Update cloudflared to v2026.10.4 @[renovate[bot]](https://github.com/apps/renovate) ([#1109](https://github.com/homeassistant-apps/app-cloudflared/pull/1109))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 @[renovate[bot]](https://github.com/apps/renovate) ([#1112](https://github.com/homeassistant-apps/app-cloudflared/pull/1112))

## 7.0.19 - 2026-10-22

### 🔒 Security

- Fixes trust in compromised eMudhra intermediate CA certificates by updating cloudflared to v2026.10.3 (fix introduced in v2026.10.2). Weak private keys of eight eMudhra intermediates allowed forged certificates for arbitrary domains, enabling interception or modification of TLS traffic. All users of v7.0.18 and earlier are advised to update immediately. See the [Cloudflare advisory](https://blog.cloudflare.com/emudhra-certificate-compromise) for details. (#1106, #1105)

### ⬆️ Dependency updates

- Update yq to 4.53.3-r2 [@elcajon](https://github.com/elcajon) ([#1104](https://github.com/homeassistant-apps/app-cloudflared/pull/1104))
- ⬆️ Update cloudflared to v2026.10.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1103](https://github.com/homeassistant-apps/app-cloudflared/pull/1103))
- ⬆️ Update cloudflared to v2026.10.3 @[renovate[bot]](https://github.com/apps/renovate) ([#1105](https://github.com/homeassistant-apps/app-cloudflared/pull/1105))

## 7.0.18 - 2026-10-16

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.7 @[renovate[bot]](https://github.com/apps/renovate) ([#1097](https://github.com/homeassistant-apps/app-cloudflared/pull/1097))
- ⬆️ Update cloudflared to v2026.10.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1098](https://github.com/homeassistant-apps/app-cloudflared/pull/1098))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.8 @[renovate[bot]](https://github.com/apps/renovate) ([#1099](https://github.com/homeassistant-apps/app-cloudflared/pull/1099))
- ⬆️ Update cloudflared to v2026.10.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1101](https://github.com/homeassistant-apps/app-cloudflared/pull/1101))

## 7.0.17 - 2026-09-28

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.9.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1088](https://github.com/homeassistant-apps/app-cloudflared/pull/1088))
- ⬆️ Update docker/setup-buildx-action action to v4.4.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1090](https://github.com/homeassistant-apps/app-cloudflared/pull/1090))
- ⬆️ Update docker/build-push-action action to v7.4.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1089](https://github.com/homeassistant-apps/app-cloudflared/pull/1089))
- ⬆️ Update docker/setup-qemu-action action to v4.4.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1091](https://github.com/homeassistant-apps/app-cloudflared/pull/1091))
- ⬆️ Update docker/setup-buildx-action action to v4.4.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1092](https://github.com/homeassistant-apps/app-cloudflared/pull/1092))
- ⬆️ Update cloudflared to v2026.9.3 @[renovate[bot]](https://github.com/apps/renovate) ([#1093](https://github.com/homeassistant-apps/app-cloudflared/pull/1093))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.6 @[renovate[bot]](https://github.com/apps/renovate) ([#1094](https://github.com/homeassistant-apps/app-cloudflared/pull/1094))

## 7.0.16 - 2026-09-11

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.9.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1086](https://github.com/homeassistant-apps/app-cloudflared/pull/1086))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.5 @[renovate[bot]](https://github.com/apps/renovate) ([#1087](https://github.com/homeassistant-apps/app-cloudflared/pull/1087))

## 7.0.14 - 2026-08-15

### 🐛 Bug fixes

- fix: fix regressions in 7.0.12-13 [@RonaldPhilipsen](https://github.com/RonaldPhilipsen) ([#1063](https://github.com/homeassistant-apps/app-cloudflared/pull/1063))

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.8.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1064](https://github.com/homeassistant-apps/app-cloudflared/pull/1064))
- ⬆️ Update cloudflared to v2026.8.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1065](https://github.com/homeassistant-apps/app-cloudflared/pull/1065))
- ⬆️ Update cloudflared to v2026.8.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1067](https://github.com/homeassistant-apps/app-cloudflared/pull/1067))

## 7.0.13 - 2026-08-08

### 🐛 Bug fixes

- fix: ha_config_file could still overwrite ssl parameter when already set  [@RonaldPhilipsen](https://github.com/RonaldPhilipsen) ([#1057](https://github.com/homeassistant-apps/app-cloudflared/pull/1057))

## 7.0.12 - 2026-08-07

### 🚀 Enhancements

- fix: read configured http port from http config [@RonaldPhilipsen](https://github.com/RonaldPhilipsen) ([#1049](https://github.com/homeassistant-apps/app-cloudflared/pull/1049))

### 📚 Documentation

- Update http settings documentation [@brenner-tobias](https://github.com/brenner-tobias) ([#1054](https://github.com/homeassistant-apps/app-cloudflared/pull/1054))

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1050](https://github.com/homeassistant-apps/app-cloudflared/pull/1050))

## 7.0.11 - 2026-07-29

### 🧰 Maintenance

- Use official release drafter, as a standalone workflow, without delay [@lmagyar](https://github.com/lmagyar) ([#1041](https://github.com/homeassistant-apps/app-cloudflared/pull/1041))

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.7.3 @[renovate[bot]](https://github.com/apps/renovate) ([#1043](https://github.com/homeassistant-apps/app-cloudflared/pull/1043))
- ⬆️ Update docker/login-action action to v4.5.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1044](https://github.com/homeassistant-apps/app-cloudflared/pull/1044))
- ⬆️ Update docker/login-action action to v4.5.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1045](https://github.com/homeassistant-apps/app-cloudflared/pull/1045))
- ⬆️ Update docker/login-action action to v4.5.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1046](https://github.com/homeassistant-apps/app-cloudflared/pull/1046))
- ⬆️ Update docker/login-action action to v4.6.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1047](https://github.com/homeassistant-apps/app-cloudflared/pull/1047))

## 7.0.10 - 2026-07-16

### 🧰 Maintenance

- Refresh devcontainer [@felipecrs](https://github.com/felipecrs) ([#1031](https://github.com/homeassistant-apps/app-cloudflared/pull/1031))

### ⬆️ Dependency updates

- ⬆️ Update docker/build-push-action action to v7.3.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1032](https://github.com/homeassistant-apps/app-cloudflared/pull/1032))
- ⬆️ Update docker/login-action action to v4.4.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1033](https://github.com/homeassistant-apps/app-cloudflared/pull/1033))
- ⬆️ Update docker/setup-qemu-action action to v4.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1036](https://github.com/homeassistant-apps/app-cloudflared/pull/1036))
- ⬆️ Update docker/setup-buildx-action action to v4.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1035](https://github.com/homeassistant-apps/app-cloudflared/pull/1035))
- ⬆️ Update ghcr.io/home-assistant/devcontainer Docker tag to v6 @[renovate[bot]](https://github.com/apps/renovate) ([#1037](https://github.com/homeassistant-apps/app-cloudflared/pull/1037))
- ⬆️ Update cloudflared to v2026.7.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1038](https://github.com/homeassistant-apps/app-cloudflared/pull/1038))
- ⬆️ Update cloudflared to v2026.7.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1040](https://github.com/homeassistant-apps/app-cloudflared/pull/1040))

## 7.0.9 - 2026-06-24

### ⬆️ Dependency updates

- ⬆️ Update cloudflared to v2026.6.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1027](https://github.com/homeassistant-apps/app-cloudflared/pull/1027))
- ⬆️ Update actions/checkout action to v7 @[renovate[bot]](https://github.com/apps/renovate) ([#1028](https://github.com/homeassistant-apps/app-cloudflared/pull/1028))
- ⬆️ Update App (Add-on) base image to v21 @[renovate[bot]](https://github.com/apps/renovate) ([#1029](https://github.com/homeassistant-apps/app-cloudflared/pull/1029))

## 7.0.8 - 2026-06-10

### ⬆️ Dependency updates

- Update YQ version to 4.49.2-r6 in Dockerfile [@sir-Unknown](https://github.com/sir-Unknown) ([#1016](https://github.com/homeassistant-apps/app-cloudflared/pull/1016))
- ⬆️ Update docker/build-push-action action to v7.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1017](https://github.com/homeassistant-apps/app-cloudflared/pull/1017))
- ⬆️ Update docker/login-action action to v4.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1018](https://github.com/homeassistant-apps/app-cloudflared/pull/1018))
- ⬆️ Update docker/setup-buildx-action action to v4.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1020](https://github.com/homeassistant-apps/app-cloudflared/pull/1020))
- ⬆️ Update cloudflared to v2026.5.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1019](https://github.com/homeassistant-apps/app-cloudflared/pull/1019))
- ⬆️ Update cloudflared to v2026.5.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1021](https://github.com/homeassistant-apps/app-cloudflared/pull/1021))
- ⬆️ Update docker/setup-qemu-action action to v4.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1022](https://github.com/homeassistant-apps/app-cloudflared/pull/1022))
- ⬆️ Update cloudflared to v2026.6.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1025](https://github.com/homeassistant-apps/app-cloudflared/pull/1025))
- ⬆️ Update App (Add-on) base image to v20.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1024](https://github.com/homeassistant-apps/app-cloudflared/pull/1024))

## 7.0.7 - 2026-05-15

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20.1.1 @[renovate[bot]](https://github.com/apps/renovate) ([#1011](https://github.com/homeassistant-apps/app-cloudflared/pull/1011))
- ⬆️ Update cloudflared to v2026.5.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1013](https://github.com/homeassistant-apps/app-cloudflared/pull/1013))

## 7.0.6 - 2026-04-26

### 📚 Documentation

- Add_updated_screenshots [@brenner-tobias](https://github.com/brenner-tobias) ([#998](https://github.com/homeassistant-apps/app-cloudflared/pull/998))

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20.0.2 @[renovate[bot]](https://github.com/apps/renovate) ([#1000](https://github.com/homeassistant-apps/app-cloudflared/pull/1000))
- Update yq to 4.49.2-r5 [@brenner-tobias](https://github.com/brenner-tobias) ([#1004](https://github.com/homeassistant-apps/app-cloudflared/pull/1004))
- ⬆️ Update docker/login-action action to v4.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1005](https://github.com/homeassistant-apps/app-cloudflared/pull/1005))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20.0.4 @[renovate[bot]](https://github.com/apps/renovate) ([#1002](https://github.com/homeassistant-apps/app-cloudflared/pull/1002))
- ⬆️ Update docker/build-push-action action to v7.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1003](https://github.com/homeassistant-apps/app-cloudflared/pull/1003))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20.1.0 @[renovate[bot]](https://github.com/apps/renovate) ([#1008](https://github.com/homeassistant-apps/app-cloudflared/pull/1008))

## 7.0.5 - 2026-03-20

### ⬆️ Dependency updates

- ⬆️ Update yq to 4.49.2-r4 [@elcajon](https://github.com/elcajon) ([#995](https://github.com/homeassistant-apps/app-cloudflared/pull/995))
- ⬆️ Update cloudflared to v2026.3.0 @[renovate[bot]](https://github.com/apps/renovate) ([#994](https://github.com/homeassistant-apps/app-cloudflared/pull/994))

## 7.0.4 - 2026-03-06

### 🧰 Maintenance

- Use homeassistant-apps/.github repo's release-drafter.yml [@lmagyar](https://github.com/lmagyar) ([#989](https://github.com/homeassistant-apps/app-cloudflared/pull/989))

### ⬆️ Dependency updates

- ⬆️ Update docker/build-push-action action to v6.19.0 @[renovate[bot]](https://github.com/apps/renovate) ([#981](https://github.com/homeassistant-apps/app-cloudflared/pull/981))
- ⬆️ Update docker/build-push-action action to v6.19.1 @[renovate[bot]](https://github.com/apps/renovate) ([#982](https://github.com/homeassistant-apps/app-cloudflared/pull/982))
- ⬆️ Update docker/build-push-action action to v6.19.2 @[renovate[bot]](https://github.com/apps/renovate) ([#984](https://github.com/homeassistant-apps/app-cloudflared/pull/984))
- ⬆️ Update docker/login-action action to v4 @[renovate[bot]](https://github.com/apps/renovate) ([#990](https://github.com/homeassistant-apps/app-cloudflared/pull/990))
- ⬆️ Update docker/setup-qemu-action action to v4 @[renovate[bot]](https://github.com/apps/renovate) ([#991](https://github.com/homeassistant-apps/app-cloudflared/pull/991))
- ⬆️ Update docker/setup-buildx-action action to v4 @[renovate[bot]](https://github.com/apps/renovate) ([#992](https://github.com/homeassistant-apps/app-cloudflared/pull/992))
- ⬆️ Update docker/build-push-action action to v7 @[renovate[bot]](https://github.com/apps/renovate) ([#993](https://github.com/homeassistant-apps/app-cloudflared/pull/993))

## 7.0.3 - 2026-02-08

### ⬆️ Dependency updates

- ⬆️ Update yq to 4.49.2-r3 [@elcajon](https://github.com/elcajon) ([#979](https://github.com/homeassistant-apps/app-cloudflared/pull/979))
- ⬆️ Update cloudflared to v2026.2.0 @[renovate[bot]](https://github.com/apps/renovate) ([#978](https://github.com/homeassistant-apps/app-cloudflared/pull/978))

## 7.0.2 - 2026-01-29

### 🧰 Maintenance

- Modify release drafter template [@lmagyar](https://github.com/lmagyar) ([#956](https://github.com/homeassistant-apps/app-cloudflared/pull/956))
- Run release drafter as last job in CI [@lmagyar](https://github.com/lmagyar) ([#959](https://github.com/homeassistant-apps/app-cloudflared/pull/959))
- Add PR's url to the release draft [@lmagyar](https://github.com/lmagyar) ([#963](https://github.com/homeassistant-apps/app-cloudflared/pull/963))

### 📚 Documentation

- Remove legacy architectures, Remove broken badges [@brenner-tobias](https://github.com/brenner-tobias) ([#960](https://github.com/homeassistant-apps/app-cloudflared/pull/960))
- Add LICENSE.md [@brenner-tobias](https://github.com/brenner-tobias) ([#961](https://github.com/homeassistant-apps/app-cloudflared/pull/961))
- Update Remote Managed Tunnel Documentation (Wiki) [@elcajon](https://github.com/elcajon) ([#973](https://github.com/homeassistant-apps/app-cloudflared/pull/973))

### ⬆️ Dependency updates

- ⬆️ Update docker/setup-buildx-action action to v3.12.0 @[renovate[bot]](https://github.com/apps/renovate) ([#957](https://github.com/homeassistant-apps/app-cloudflared/pull/957))
- ⬆️ Update yq to v4.47.2-r3 @[renovate[bot]](https://github.com/apps/renovate) ([#966](https://github.com/homeassistant-apps/app-cloudflared/pull/966))
- ⬆️ Update cloudflared to v2026 @[renovate[bot]](https://github.com/apps/renovate) ([#968](https://github.com/homeassistant-apps/app-cloudflared/pull/968))
- ⬆️ Update cloudflared to v2026.1.2 @[renovate[bot]](https://github.com/apps/renovate) ([#972](https://github.com/homeassistant-apps/app-cloudflared/pull/972))
- ⬆️ Update yq to 4.49.2-r2 [@elcajon](https://github.com/elcajon) ([#975](https://github.com/homeassistant-apps/app-cloudflared/pull/975))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20 @[renovate[bot]](https://github.com/apps/renovate) ([#974](https://github.com/homeassistant-apps/app-cloudflared/pull/974))
- ⬆️ Update docker/login-action action to v3.7.0 @[renovate[bot]](https://github.com/apps/renovate) ([#976](https://github.com/homeassistant-apps/app-cloudflared/pull/976))
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v20.0.1 @[renovate[bot]](https://github.com/apps/renovate) ([#977](https://github.com/homeassistant-apps/app-cloudflared/pull/977))

## 7.0.1 - 2025-12-08

### What’s changed

### 🧰 Maintenance

- Update Add-on CI [@elcajon](https://github.com/elcajon) (#949)
- Update CI [@elcajon](https://github.com/elcajon) (#951)

### 📚 Documentation

- Update docs [@elcajon](https://github.com/elcajon) (#954)

### ⬆️ Dependency updates

- ⬆️ Update actions/checkout action to v6 @[renovate[bot]](https://github.com/apps/renovate) (#947)

[//]: # (do not remove these and the surrounding blank lines)
[//]: # (generated by the repository updater action)

