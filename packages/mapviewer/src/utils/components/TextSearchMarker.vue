<script setup>
/**
 * Component to mark matching pattern within a text using HTML element in a safe manner.
 *
 * <span>{{ non_matching }}</span> <span :class="classes">{{ matching_pattern }}</span> <span>{{
 * non_matching }}</span>
 */
import DOMPurify from 'dompurify'
import { computed } from 'vue'

import { segmentizeMatch } from '@/utils/utils'

// Tags used in search result titles (search service: b, i; search.api.js: strong, br)
const SANITIZE_OPTIONS = { ALLOWED_TAGS: ['b', 'i', 'strong', 'br'], ALLOWED_ATTR: [] }

const { text, search, markers } = defineProps({
    /**
     * Text to mark matching pattern
     *
     * @type {String}
     */
    text: {
        type: String,
        required: true,
    },
    /**
     * Allow simple formatting tags (b, i, strong, ...) in text. The text is sanitized before it is
     * rendered, as it can contain user data (e.g. the name of a KML feature).
     *
     * @type {Boolean}
     */
    allowHtml: { type: Boolean, default: false },
    /**
     * Search pattern to match for marking in text. Can be either a string or a Regular Expression
     *
     * @default '' Empty string
     * @type {String | RegExp}
     */
    search: {
        type: [String, RegExp],
        default: '',
    },
    /**
     * List of class to use as markers for matching text.
     *
     * @default ['fw-bolder', 'bg-info', 'bg-opacity-25'] Default to bold
     * @type {[String]}
     */
    markers: {
        type: [Array, String],
        default: new Array(['fw-bold', 'bg-info', 'bg-opacity-25']),
    },
})

const segments = computed(() => segmentizeMatch(text, search))

const emit = defineEmits(['click'])

function getClasses(match) {
    if (match) {
        return markers
    }
    return []
}
</script>

<template>
    <span
        v-if="allowHtml"
        @click="emit('click')"
    >
        <!-- eslint-disable vue/no-v-html-->
        <span
            v-for="(segment, index) in segments"
            :key="`${segment.text}-${index}`"
            :class="getClasses(segment.match)"
            :data-cy="`segment${segment.match ? '-match' : ''}`"
            v-html="DOMPurify.sanitize(segment.text, SANITIZE_OPTIONS)"
        />
        <!-- eslint-enable vue/no-v-html-->
    </span>
    <span
        v-else
        @click="emit('click')"
    >
        <span
            v-for="(segment, index) in segments"
            :key="`${segment.text}-${index}`"
            :class="getClasses(segment.match)"
            :data-cy="`segment${segment.match ? '-match' : ''}`"
        >
            {{ segment.text }}
        </span>
    </span>
</template>
