<template>
  <v-app>
    <v-main class="dashboard-neon">
      <v-container>
        <!-- Header -->
        <header class="header d-flex align-center justify-space-between">
          <h1 class="title-neon">⚡ Smart Power Control</h1>
          <v-btn icon class="btn-back" @click="$router.push('/showData')">
            <v-icon size="28">mdi-arrow-left-bold-circle</v-icon>
          </v-btn>
        </header>

        <!-- Power Status -->
        <section class="status-wrapper d-flex flex-column align-center my-12">
          <div class="status-circle" :class="{ on: power==='1' }">
            <v-icon class="status-icon" size="100">
              {{ power==='1' ? 'mdi-flash' : 'mdi-flash-outline' }}
            </v-icon>
          </div>
          <p class="status-text mt-6">
            {{ power==='1' ? '⚡ ระบบเปิดอยู่' : '💤 ระบบปิดอยู่' }}
          </p>
        </section>

        <!-- Switch Control -->
        <section class="switch-control d-flex justify-center">
          <v-switch
            v-model="powerSwitch"
            inset
            color="yellow accent-4"
            class="switch-large"
            @change="togglePower"
          >
            <template #label>
              <span :class="power==='1' ? 'text-on' : 'text-off'">
                {{ power==='1' ? 'เปิดไฟ' : 'ปิดไฟ' }}
              </span>
            </template>
          </v-switch>
        </section>

        <!-- Lightning Animation -->
        <div class="lightning-wrapper">
          <div class="lightning" v-for="n in 3" :key="n"></div>
        </div>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import mqtt from "mqtt";

export default {
  data() {
    return {
      power: "0",
      powerSwitch: false,
      client: null,
      isConnected: false,
      POWER_TOPIC: "panupong1",
      POWER_RESP: "re_panupong1",
      MQTT_SERVER: "ws://broker.hivemq.com:8000/mqtt",
    };
  },
  mounted() {
    this.connectMQTT();
  },
  beforeUnmount() {
    if (this.client) this.client.end();
  },
  methods: {
    connectMQTT() {
      this.client = mqtt.connect(this.MQTT_SERVER);

      this.client.on("connect", () => {
        console.log("MQTT Connected");
        this.isConnected = true;
        this.client.subscribe(this.POWER_RESP);
      });

      this.client.on("message", (topic, msg) => {
        if (topic === this.POWER_RESP) {
          this.power = msg.toString();
          this.powerSwitch = this.power === "1";
        }
      });

      this.client.on("error", (err) => {
        console.error("MQTT Error:", err);
      });
    },

    togglePower() {
      const val = this.powerSwitch ? "1" : "0";
      if (this.client && this.client.connected) {
        this.client.publish(this.POWER_TOPIC, val, { qos: 1, retain: true });
        this.power = val;
      }
    },
  },
};
</script>

<style scoped>
.dashboard-neon {
  min-height: 100vh;
  background: radial-gradient(circle at top right, #0a0a0a, #1a1a2e, #162447);
  color: #fff;
  font-family: 'Orbitron', sans-serif;
  position: relative;
  overflow: hidden;
  padding: 2rem;
}

/* Header */
.header {
  border-bottom: 2px solid rgba(255,255,255,0.1);
  padding-bottom: 1rem;
}
.title-neon {
  font-size: 2rem;
  font-weight: 900;
  color: #ffe600;
  text-shadow: 0 0 10px #ffe600, 0 0 20px #ffea00, 0 0 40px #ffd500;
}
.btn-back {
  color: #ffe600;
  transition: transform 0.3s;
}
.btn-back:hover { transform: rotate(-15deg) scale(1.2); }

/* Status Section */
.status-wrapper { text-align: center; position: relative; }
.status-circle {
  width: 180px; height: 180px;
  border-radius: 50%;
  display: flex; justify-content: center; align-items: center;
  background: rgba(255,255,255,0.05);
  box-shadow: 0 0 20px rgba(255,255,0,0.2);
  transition: all 0.5s ease-in-out;
}
.status-circle.on {
  background: rgba(255,255,0,0.15);
  box-shadow: 0 0 60px #ffe600, 0 0 120px #ffd500;
}
.status-icon { color: #fff; animation: glow 1.5s infinite alternate; }
.status-text { font-size: 1.4rem; margin-top: 1rem; text-shadow: 0 0 5px #ffe600; }

@keyframes glow {
  0% { text-shadow: 0 0 5px #ffe600; }
  50% { text-shadow: 0 0 15px #fff700; }
  100% { text-shadow: 0 0 30px #ffea00; }
}

/* Switch */
.switch-control { margin-top: 2rem; }
.switch-large { transform: scale(1.4); }
.text-on { color: #ffff33; font-weight: bold; }
.text-off { color: #ff4500; font-weight: bold; }

/* Lightning Animation */
.lightning-wrapper {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  pointer-events: none;
}
.lightning {
  position: absolute;
  width: 2px; height: 100px;
  background: linear-gradient(to bottom, #fff, transparent);
  animation: lightning-flicker 2s infinite;
  opacity: 0;
}
.lightning:nth-child(1) { left: 10%; animation-delay: 0s; }
.lightning:nth-child(2) { left: 50%; animation-delay: 0.5s; }
.lightning:nth-child(3) { left: 80%; animation-delay: 1s; }

@keyframes lightning-flicker {
  0%, 80%, 100% { opacity: 0; transform: translateY(0); }
  85% { opacity: 1; transform: translateY(20px); }
  90% { opacity: 0.8; transform: translateY(40px); }
  95% { opacity: 0; transform: translateY(60px); }
}
</style>
