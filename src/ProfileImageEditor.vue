<template>
  <div class="profile-demo">
    <div class="profile-section">
      <div class="profile-image-wrapper">
        <img
          v-if="currentImage"
          :src="currentImage"
          alt="Profile"
          class="profile-image"
        />
        <div v-else class="profile-placeholder">
          No image
        </div>
      </div>
      <button @click="openEditor" class="btn-edit">Edit</button>
    </div>

    <PinturaEditorModal
      v-bind="editorConfig"
      v-if="editorVisible"
      :src="currentImage || src"
      @pintura:hide="editorVisible = false"
      @pintura:process="handleProcess($event)"
      @pintura:loadabort="editorVisible = false"
    />
  </div>
</template>

<script>
import { PinturaEditorModal } from "@pqina/vue-pintura";
import {
  getEditorDefaults,
  setPlugins,
  plugin_crop,
  plugin_finetune,
} from "@pqina/pintura";

import "@pqina/pintura/pintura.css";

// Set the plugins globally
setPlugins(plugin_crop, plugin_finetune);

export default {
  name: "ProfileImageEditor",
  components: {
    PinturaEditorModal,
  },
  methods: {
    openEditor() {
      this.editorVisible = true;
    },
    handleProcess(event) {
      this.currentImage = URL.createObjectURL(event.detail.dest);
      this.editorVisible = false;
    },
  },
  data() {
    return {
      editorVisible: false,
      src: "image.jpeg",
      currentImage: "image.jpeg",
      editorConfig: {
        ...getEditorDefaults(),
        // Only show crop and finetune utilities
        utils: ['crop', 'finetune'],
        // Crop settings - enables zoom and move focus
        imageCropAspectRatio: undefined, // Allow free crop
        cropEnableButtonRotateLeft: true,
        cropEnableRotationInput: true,
        cropEnableZoom: true,
        cropEnableZoomInput: true,
        cropEnableImageSelection: true,
        // Finetune options - rotation is key here
        finetuneOptions: [
          ['rotation', 'Rotation'],
        ],
      },
    };
  },
};
</script>

<style scoped>
/* GoFundRaise Variables */
:root {
  --gf-orange: #EF482C;
  --gf-white: #ffffff;
  --gf-dark-grey: #333;
  --gf-grey: #A6A6A6;
  --gf-light-grey: #f8f8f8;
  --gf-border-grey: #CECECE;
}

.profile-demo {
  max-width: 600px;
  margin: 0 auto;
  padding: 32px 16px;
}

.profile-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.profile-image-wrapper {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  overflow: hidden;
  border: 2px solid var(--gf-border-grey);
  background: var(--gf-light-grey);
}

.profile-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.profile-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--gf-grey);
  font-family: 'Inter', '-apple-system', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size: 14px;
}

.btn-edit {
  background-color: var(--gf-orange);
  color: var(--gf-white);
  border: none;
  border-radius: 8px;
  padding: 12px 32px;
  font-family: 'Inter', '-apple-system', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.btn-edit:hover {
  opacity: 0.9;
}

.btn-edit:active {
  opacity: 0.8;
}
</style>

<style>
/* Pintura Editor GoFundRaise Theme */
.pintura-editor {
  --color-background: 255, 255, 255;
  --color-foreground: 51, 51, 51;
  --color-primary: 239, 72, 44;
  box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.1);
  font-family: 'Inter', '-apple-system', 'Helvetica Neue', Helvetica, Arial, sans-serif !important;
}

.pintura-editor button {
  border-radius: 8px;
}

/* Style the main action buttons */
.PinturaButton {
  border-radius: 8px !important;
}

/* Modal overlay */
.PinturaRootWrapper {
  background-color: rgba(0, 0, 0, 0.7);
}
</style>
