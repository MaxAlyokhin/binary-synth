<script setup>
import pack from '../package.json'
import ControlPanel from './components/ControlPanel/ControlPanel.vue'
import Status from './components/Status.vue'

import { useFileStore, useSettingsStore } from './stores/globalStore.js'

const file = useFileStore()
const settings = useSettingsStore()
</script>

<template>
    <div class="bs" :class="{ 'bs--stub': !file.loaded, 'bs--compact': settings.isCompactMode }">
        <div>
            <ControlPanel />
            <div class="about" :class="{ 'about--compact-hidden': settings.isCompactMode }">
                <span class="about__hint">Press P for compact mode</span>
                <a href="https://github.com/MaxAlyokhin/binary-synth" target="_blank" rel="noopener noreferrer">About and sources ({{ pack.version }})</a>
                <a href="https://dfap.stranno.su" target="_blank" rel="noopener noreferrer">by DFAP</a>
            </div>
        </div>
        <Status :class="{ 'status--compact': settings.isCompactMode }" />
    </div>
</template>

<style lang="scss" scoped>
.bs {
    height: 100%;
    width: 100%;
    display: flex;
    gap: 25px;
    padding: 40px;
    justify-content: center;

    @media (max-width: 1023px) {
        justify-content: unset;
        width: auto;
        padding: 20px;
    }

    @media (max-width: 675px) {
        flex-direction: column;

        &.bs--compact {
            padding: 5px;
            gap: 0px;
        }
    }

    &--stub {
        opacity: 0;
        position: fixed;
    }

    .about {
        padding-top: 10px;
        text-align: center;
        display: flex;
        flex-direction: column;
        align-items: center;
        color: rgb(101, 106, 113);

        &__hint {
            font-size: 10px;
            margin-bottom: 4px;
            opacity: 0.7;
        }

        @media (max-width: 675px) {
            &.about--compact-hidden {
                display: none;
            }
        }

        a {
            text-decoration: none;
            color: rgb(101, 106, 113);

            &:hover {
                text-decoration: underline;
            }
        }
    }
}
</style>
