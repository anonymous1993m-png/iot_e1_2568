<template>
  <v-app>
    <v-main class="bg-gradient">
      <v-container class="pa-6">
        <!-- Header Toolbar -->
        <v-sheet rounded elevation="4" class="mb-6 header-sheet">
          <v-toolbar flat>
            <v-toolbar-title class="text-white">
              <v-icon left color="yellow lighten-3">mdi-flash</v-icon>
              สมาชิก
            </v-toolbar-title>

            <v-spacer></v-spacer>

            <v-btn color="blue darken-1" class="me-2" @click="goDashboard">
              <v-icon left>mdi-view-dashboard</v-icon>
              Dashboard
            </v-btn>

            <v-btn color="red darken-1" class="me-2" @click="logout">
              <v-icon left>mdi-logout</v-icon>
              Logout
            </v-btn>

            <v-btn color="green darken-1" prepend-icon="mdi-plus" rounded @click="add">
              เพิ่มสมาชิก
            </v-btn>
          </v-toolbar>
        </v-sheet>

        <!-- Data Table -->
        <v-data-table
          :headers="headers"
          :items="books"
          :hide-default-footer="books.length < 11"
          class="elevation-4 table-glow"
        >
          <!-- Actions -->
          <template v-slot:item.actions="{ item }">
            <div class="d-flex gap-3 justify-end">
              <v-btn icon @click="edit(item.id)" class="btn-action">
                <v-icon color="yellow lighten-3">mdi-pencil</v-icon>
              </v-btn>
              <v-btn icon @click="remove(item.id)" class="btn-action">
                <v-icon color="red lighten-2">mdi-delete</v-icon>
              </v-btn>
            </div>
          </template>

          <!-- No data -->
          <template v-slot:no-data>
            <v-btn color="blue lighten-2" rounded @click="reset">
              โหลดข้อมูลใหม่
            </v-btn>
          </template>
        </v-data-table>

        <!-- Dialog Add/Edit -->
        <v-dialog v-model="dialog" max-width="500px">
          <v-card>
            <v-card-title class="headline text-white bg-blue darken-2">
              {{ isEditing ? "แก้ไขสมาชิก" : "เพิ่มสมาชิกใหม่" }}
            </v-card-title>

            <v-card-text>
              <v-row dense>
                <v-col cols="12">
                  <v-text-field v-model="record.email" label="E-mail"></v-text-field>
                </v-col>
                <v-col cols="12">
                  <v-text-field v-model="record.password" label="Password" type="password"></v-text-field>
                </v-col>
                <v-col cols="12">
                  <v-select v-model="record.status" :items="['1','0']" label="Status"></v-select>
                </v-col>
                <v-col cols="12">
                  <v-text-field v-model="record.dep" label="Department"></v-text-field>
                </v-col>
              </v-row>
            </v-card-text>

            <v-divider></v-divider>

            <v-card-actions>
              <v-btn text @click="dialog=false">ยกเลิก</v-btn>
              <v-spacer></v-spacer>
              <v-btn color="green darken-1" @click="save">บันทึก</v-btn>
            </v-card-actions>
          </v-card>
        </v-dialog>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      books: [],
      dialog: false,
      isEditing: false,
      record: { email: "", password: "", status: "1", dep: "" },
      headers: [
        { title: "ID", key: "id" },
        { title: "E-mail", key: "email" },
        { title: "Password", key: "password" },
        { title: "Status", key: "status" },
        { title: "Department", key: "dep" },
        { title: "Actions", key: "actions" },
      ],
    };
  },
  async mounted() {
    const token = localStorage.getItem("token");
    if (!token) this.$router.push("/login");
    await this.loadData();
  },
  methods: {
    async loadData() {
      try {
        const token = localStorage.getItem("token");
        const response = await axios.get("http://localhost:7000/", {
          headers: { Authorization: `Bearer ${token}` },
        });
        this.books = response.data;
      } catch (error) {
        console.error("Error loading data:", error);
      }
    },
    goDashboard() { this.$router.push("/dashboard"); },
    logout() { localStorage.removeItem("token"); this.$router.push("/login"); },
    add() { this.isEditing = false; this.record = { email: "", password: "", status: "1", dep: "" }; this.dialog = true; },
    edit(id) { this.isEditing = true; const found = this.books.find(b => b.id===id); this.record={...found}; this.dialog=true; },
    async remove(id) { if(!confirm("คุณแน่ใจว่าต้องการลบ?")) return; try { await axios.delete(`http://localhost:7000/delete-user/${id}`); await this.loadData(); } catch(e){console.error(e);} },
    async save() { try { if(this.isEditing) { await axios.post(`http://localhost:7000/edit-user/${this.record.id}`, this.record, { headers: {"Content-Type":"application/json"} }); } else { await axios.post("http://localhost:7000/insert", this.record, { headers: {"Content-Type":"application/json"} }); } this.dialog=false; await this.loadData(); } catch(e){console.error(e);} },
    reset() { this.dialog=false; this.loadData(); },
  },
};
</script>

<style scoped>
.text-white {
  color: #ffe600; /* สีเหลืองสด */
  font-weight: bold;
  text-shadow: 0 0 5px #ffe600, 0 0 10px #ffd500;
}
.bg-gradient {
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  min-height: 100vh;
}
.header-sheet {
  background: linear-gradient(to right, #4facfe, #00f2fe);
}
.table-glow {
  border-radius: 10px;
  overflow: hidden;
  background: rgba(255,255,255,0.95);
  box-shadow: 0 0 20px rgba(255,255,255,0.4);
}
.btn-action {
  transition: transform 0.2s;
}
.btn-action:hover {
  transform: scale(1.1);
}
</style>
