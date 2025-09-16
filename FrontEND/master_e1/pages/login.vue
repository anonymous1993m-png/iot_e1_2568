<template>
  <v-app>
    <v-main class="login-page">
      <v-container class="d-flex align-center justify-center fill-height">
        <v-card class="login-card" elevation="12">
          <!-- Title -->
          <v-card-title class="title-text">
            ⚡ Neon Login
          </v-card-title>

          <!-- Form -->
          <v-card-text>
            <v-form ref="form" v-model="isValid">
              <!-- Email -->
              <v-text-field
                v-model="email"
                :rules="[rules.required, rules.email]"
                label="Email Address"
                placeholder="you@example.com"
                prepend-inner-icon="mdi-email-outline"
                variant="outlined"
                rounded
                clearable
                class="mb-4 neon-input"
              ></v-text-field>

              <!-- Password -->
              <v-text-field
                v-model="password"
                :rules="[rules.required]"
                label="Password"
                placeholder="••••••••"
                type="password"
                prepend-inner-icon="mdi-lock-outline"
                variant="outlined"
                rounded
                clearable
                class="neon-input"
              ></v-text-field>

              <!-- Buttons -->
              <v-btn
                class="mt-6 neon-btn"
                block
                size="large"
                rounded
                @click="doLogin"
              >
                Sign In
              </v-btn>

              <v-btn
                class="mt-3 reset-btn"
                block
                size="large"
                rounded
                variant="outlined"
                @click="reset"
              >
                Clear
              </v-btn>
            </v-form>
          </v-card-text>
        </v-card>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      email: "",
      password: "",
      isValid: false,
      rules: {
        required: (v) => !!v || "This field is required",
        email: (v) =>
          /.+@.+\..+/.test(v) || "E-mail must be valid",
      },
    };
  },
  methods: {
    async doLogin() {
      // validate form ก่อนส่ง request
      if (!this.$refs.form.validate()) return;

      try {
        const res = await axios.post("http://localhost:7000/login", {
          email: this.email,
          password: this.password,
        });

        if (res.data.status === "ok") {
          localStorage.setItem("token", res.data.token);
          alert("Login successful!");
          this.$router.push("/showData");
        } else {
          alert("Invalid email or password.");
          this.reset();
        }
      } catch (err) {
        console.error(err);
        alert("Server error. Please try again later.");
      }
    },
    reset() {
      this.email = "";
      this.password = "";
      if (this.$refs.form) this.$refs.form.resetValidation();
    },
  },
};
</script>

<style scoped>
/* Page Background */
.login-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  font-family: "Segoe UI", sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Card Styling */
.login-card {
  width: 400px;
  padding: 2.2rem;
  border-radius: 20px;
  backdrop-filter: blur(20px);
  background: rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 0, 0.4);
  box-shadow: 0 0 30px rgba(255, 255, 0, 0.5);
  text-align: center;
  color: #fff;
}

/* Title Neon */
.title-text {
  font-size: 2rem;
  font-weight: bold;
  color: #fffa00;
  text-shadow: 0 0 5px #fffa00, 0 0 15px #fff700, 0 0 30px #fff200;
  margin-bottom: 1.5rem;
}

/* Neon Inputs */
.neon-input input {
  color: #fff !important;
}
.neon-input .v-input__control {
  border: 1px solid rgba(255, 255, 0, 0.6);
  border-radius: 8px;
  box-shadow: 0 0 8px rgba(255, 255, 0, 0.5);
  transition: 0.3s;
}
.neon-input input:focus {
  box-shadow: 0 0 15px rgba(255, 255, 0, 0.8);
}

/* Neon Buttons */
.neon-btn {
  background: linear-gradient(45deg, #fff700, #fffa00);
  color: #000;
  font-weight: bold;
  box-shadow: 0 0 15px #fff700, 0 0 30px #fffa00;
  transition: 0.3s ease;
}
.neon-btn:hover {
  box-shadow: 0 0 25px #fff700, 0 0 50px #fffa00;
  transform: scale(1.05);
}

/* Reset Button */
.reset-btn {
  border-color: rgba(255, 255, 0, 0.6);
  color: #fff700;
  font-weight: bold;
  transition: 0.3s ease;
}
.reset-btn:hover {
  box-shadow: 0 0 20px #fff700;
  color: #fff;
  border-color: #fff700;
}
</style>
