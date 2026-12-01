<script setup>
import { formattedDate } from "@/Reuseables";
import { supabase } from "@/Lib/supabase";
import { onMounted, ref } from "vue";
import Swal from "sweetalert2";

const totalPlaces = ref(0);
const totalVisited = ref(0);
const totalMemories = ref(0);
const loading = ref(false);
const profileForm = ref({
  my_name: null,
  partner_name: null,
  anniversary: null,
  city: null,
  about_us: null,
});

const fetchCounts = async () => {
  loading.value = true;

  try {
    const {
      data: { user },
    } = await supabase.auth.getUser();
    const [placeCount, visitedCount, memoriesCount, profile] =
      await Promise.all([
        supabase.from("places").select("id", { count: "exact", head: true }),

        supabase
          .from("places")
          .select("status", { count: "exact", head: true })
          .eq("status", "visited"),
        supabase.from("memories").select("id", { count: "exact", head: true }),

        supabase.from("users").select("*").eq("id", user.id).single(),
      ]);

    const results = [placeCount, visitedCount, memoriesCount, profile];

    const failed = results.find((res) => res.error);

    if (failed) throw failed.error;

    totalPlaces.value = placeCount.count;
    totalVisited.value = visitedCount.count;
    totalMemories.value = memoriesCount.count;
    profileForm.value = profile.data;
  } catch (error) {
    console.error("Fetching count error", error);
  } finally {
    loading.value = false;
  }
};

onMounted(fetchCounts);

const handleProfileUpdate = async () => {
  try {
    loading.value = true;
    const {
      data: { user },
    } = await supabase.auth.getUser();

    const { data, error } = await supabase
      .from("users")
      .update(profileForm.value)
      .eq("id", user.id);

    const { data: authData, error: errorData } = await supabase.auth.updateUser(
      {
        email: profileForm.value.email,
      },
    );

    if (error && errorData) throw error;
    Swal.fire({
      title: "Success",
      text: "Success, Profile Updated",
      icon: "success",
      timer: 1500,
    });
  } catch (error) {
    Swal.fire("Error", error.message, "error");
  } finally {
    loading.value = false;
  }
};

const currentPassword = ref("");
const newPassword = ref("");
const confirmPassword = ref("");
const changeEmail = ref("");
const handleChangePassword = async () => {
  loading.value = true;
  if (newPassword.value !== confirmPassword.value) {
    Swal.fire("Error", "New Password do not match!", "error");
    return;
  }
  try {
    const { data: isValid, error: verifyError } = await supabase.rpc(
      "verify_user_password",
      { current_plain_password: currentPassword.value },
    );

    if (verifyError) throw verifyError;
    if (!isValid) {
      Swal.fire("Error", "Current password is Incorrect!", "error");
      return;
    }
    const { error: updateError } = await supabase.auth.updateUser({
      password: newPassword.value,
    });

    if (updateError) throw updateError;
    Swal.fire("Success", "Password updated successfully!", "success");
    currentPassword.value = "";
    newPassword.value = "";
    confirmPassword.value = "";
  } catch (error) {
    Swal.fire("Error", error.message, "error");
  } finally {
    loading.value = false;
  }
};
</script>

<template>
  <div class="mb-4">
    <h1 class="h3 mb-1">My Profile</h1>
    <p class="text-muted mb-0">Manage your account and couple details.</p>
  </div>

  <div class="row g-3">
    <!-- ============ LEFT: PROFILE CARD ============ -->
    <div class="col-lg-4">
      <div class="card shadow-sm text-center">
        <div class="card-body p-4">
          <div class="">
            <img
              src="/img/datedrop.png"
              class="avatar rounded-circle text-white d-inline-flex align-items-center justify-content-center fw-bold mb-3"
              style="width: 150px; height: 150px"
            />
          </div>
          <h2 class="h5 mb-0">
            {{ profileForm?.my_name }} &amp; {{ profileForm?.partner_name }}
          </h2>
          <p class="small mb-3">📍 {{ profileForm?.city }}</p>
          <label for="photoInput" class="btn btn-sm btn-rose"
            >📷 Change photo</label
          >
          <input type="file" id="photoInput" class="d-none" accept="image/*" />
          <hr />
          <p class="small text-muted mb-0">
            💕 Together since
            <strong class="text-body">{{
              formattedDate(profileForm?.anniversary)
            }}</strong>
          </p>
        </div>
        <div class="card-footer bg-white">
          <div class="row text-center g-0">
            <div class="col-4">
              <div class="h5 mb-0">{{ totalPlaces }}</div>
              <div class="small text-muted">Places</div>
            </div>
            <div class="col-4 border-start border-end">
              <div class="h5 mb-0">{{ totalVisited }}</div>
              <div class="small text-muted">Visited</div>
            </div>
            <div class="col-4">
              <div class="h5 mb-0">{{ totalMemories }}</div>
              <div class="small text-muted">Memories</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ============ RIGHT: FORMS ============ -->
    <div class="col-lg-8">
      <!-- Couple profile -->
      <form @submit.prevent="handleProfileUpdate" class="card shadow-sm mb-3">
        <div class="card-header bg-white fw-semibold">👫 Couple profile</div>
        <div class="card-body">
          <div class="row g-3">
            <div class="col-sm-6">
              <label for="pName" class="form-label">Your name</label
              ><input
                type="text"
                class="form-control"
                autocomplete="name"
                v-model="profileForm.my_name"
                required
              />
            </div>
            <div class="col-sm-6">
              <label for="pPartner" class="form-label">Partner's name</label
              ><input
                type="text"
                id="pPartner"
                class="form-control"
                v-model="profileForm.partner_name"
              />
            </div>

            <div class="col-sm-6">
              <label for="pAnniv" class="form-label">Anniversary</label
              ><input
                type="date"
                id="pAnniv"
                class="form-control"
                v-model="profileForm.anniversary"
              />
            </div>
            <div class="col-sm-6">
              <label for="pCity" class="form-label">City</label
              ><input
                type="text"
                id="pCity"
                class="form-control"
                v-model="profileForm.city"
              />
            </div>

            <div class="col-12">
              <label for="pBio" class="form-label">About us</label
              ><textarea
                id="pBio"
                class="form-control"
                rows="3"
                maxlength="200"
                placeholder="A line or two about you two"
                v-model="profileForm.about_us"
                >{{ profileForm?.about_us }}</textarea
              >
              <div class="form-text"></div>
            </div>
          </div>
        </div>
        <div
          class="card-footer bg-white d-grid d-sm-flex justify-content-sm-end gap-2"
        >
          <button type="reset" class="btn btn-light">Cancel</button>
          <button type="submit" class="btn btn-rose">Save changes</button>
        </div>
      </form>

      <!-- Change password -->
      <form class="card shadow-sm mb-3" @submit.prevent="handleChangePassword">
        <div class="card-header bg-white fw-semibold">🔒 Change password</div>
        <div class="card-body">
          <div class="row g-3">
            <div class="col-12">
              <label for="pwCurrent" class="form-label">Current password</label
              ><input
                type="password"
                id="pwCurrent"
                class="form-control"
                autocomplete="current-password"
                required
                v-model="currentPassword"
              />
            </div>
            <div class="col-sm-6">
              <label for="pwNew" class="form-label">New password</label
              ><input
                type="password"
                id="pwNew"
                class="form-control"
                autocomplete="new-password"
                required
                v-model="newPassword"
              />
              <div class="form-text">At least 8 characters.</div>
            </div>
            <div class="col-sm-6">
              <label for="pwConfirm" class="form-label"
                >Confirm new password</label
              ><input
                type="password"
                id="pwConfirm"
                class="form-control"
                autocomplete="new-password"
                required
                v-model="confirmPassword"
              />
            </div>
          </div>
        </div>
        <div
          class="card-footer bg-white d-grid d-sm-flex justify-content-sm-end"
        >
          <button type="submit" class="btn btn-rose">Update password</button>
        </div>
      </form>
    </div>
  </div>
</template>
