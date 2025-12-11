<script setup lang="ts">
import { Head } from '@inertiajs/vue3';

const highlights = [
    {
        title: 'Holistic Care',
        body: 'Guided medical, mental health, and lifestyle support tailored to every step of your transition journey.',
    },
    {
        title: 'Personal Dashboards',
        body: 'Track goals, appointments, and affirming milestones in one calm, distraction-free space.',
    },
    {
        title: 'Community First',
        body: 'Peer circles, mentors, and curated resources that celebrate your story and protect your privacy.',
    },
];

const services = [
    {
        title: 'Care Navigation',
        detail: 'Pair with affirming providers, schedule visits, and receive prep checklists that keep you ready.',
    },
    {
        title: 'Identity Portfolio',
        detail: 'Securely store documents, name-change templates, and ID timelines with gentle reminders.',
    },
    {
        title: 'Wellness Studio',
        detail: 'Breathwork, voice exercises, and guided practices crafted for grounding and confidence.',
    },
    {
        title: 'Support Circles',
        detail: 'Small-group sessions, moderated chats, and monthly live Q&As with advocates and clinicians.',
    },
];

const steps = [
    { label: 'Discover', copy: 'Clarify your goals with a guided intake and immediate resource picks.' },
    { label: 'Plan', copy: 'Build a personalized roadmap with timelines, reminders, and provider matches.' },
    { label: 'Thrive', copy: 'Celebrate milestones, track progress, and evolve your plan with your team.' },
];

const contacts = [
    { label: 'Email', value: 'care@safetransitioning.com' },
    { label: 'Phone', value: '(555) 202-2040' },
    { label: 'Community', value: 'Join our next welcome circle every Thursday.' },
];
</script>

<template>
    <Head title="Safe Transitioning" />

    <div class="min-h-screen bg-gradient-to-br from-[#b3d9ff] via-white to-[#f7cfe1] text-slate-800">
        <header class="sticky top-0 z-20 bg-white/60 backdrop-blur-md border-b border-white/60">
            <div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
                <div class="flex items-center gap-3">
                    <div class="h-10 w-10 rounded-2xl bg-gradient-to-br from-[#b3d9ff] to-[#f7cfe1] shadow-lg shadow-[#b3d9ff]/40" />
                    <div>
                        <p class="text-xs uppercase tracking-[0.2em] text-slate-600">Safe Transitioning</p>
                        <p class="text-lg font-semibold text-slate-800">Calm, clear, affirming.</p>
                    </div>
                </div>
                <nav class="hidden items-center gap-6 text-sm font-medium text-slate-700 md:flex">
                    <a href="#services" class="hover:text-[#4c7ad8]">Products</a>
                    <a href="#about" class="hover:text-[#4c7ad8]">About</a>
                    <a href="#contact" class="hover:text-[#4c7ad8]">Contact</a>
                </nav>
                <a
                    href="#contact"
                    class="rounded-full bg-[#4c7ad8] px-4 py-2 text-sm font-semibold text-white shadow-lg shadow-[#4c7ad8]/30 hover:translate-y-[-1px] transition"
                >
                    Start a conversation
                </a>
            </div>
        </header>

        <main class="mx-auto flex max-w-6xl flex-col gap-16 px-6 pb-20 pt-10 lg:pt-14">
            <section
                class="grid gap-10 rounded-3xl bg-white/70 p-8 shadow-[0_30px_80px_-45px_rgba(76,122,216,0.6)] ring-1 ring-white/70 lg:grid-cols-2 lg:items-center"
            >
                <div class="space-y-6">
                    <p class="inline-flex items-center gap-2 rounded-full bg-[#f7cfe1]/70 px-3 py-1 text-xs font-semibold text-[#9c3a6c]">
                        New · Safe Transitioning
                    </p>
                    <h1 class="text-4xl font-bold leading-tight text-slate-900 sm:text-5xl">
                        A gentle platform for every step of your affirming journey.
                    </h1>
                    <p class="text-lg leading-relaxed text-slate-700">
                        We blend care navigation, community, and calm design so you can move with confidence. Your identity,
                        your pace—supported by people who respect your privacy and celebrate your milestones.
                    </p>
                    <div class="flex flex-wrap gap-3">
                        <a
                            href="#services"
                            class="rounded-full bg-[#4c7ad8] px-5 py-3 text-sm font-semibold text-white shadow-lg shadow-[#4c7ad8]/30 transition hover:translate-y-[-1px]"
                        >
                            Explore products
                        </a>
                        <a
                            href="#contact"
                            class="rounded-full border border-slate-200 px-5 py-3 text-sm font-semibold text-slate-800 bg-white/80 hover:border-[#4c7ad8]"
                        >
                            Talk with us
                        </a>
                    </div>
                    <div class="grid gap-4 sm:grid-cols-3">
                        <div
                            v-for="item in highlights"
                            :key="item.title"
                            class="rounded-2xl border border-white/80 bg-white/80 p-4 shadow-sm shadow-[#b3d9ff]/30"
                        >
                            <h3 class="text-sm font-semibold text-slate-900">{{ item.title }}</h3>
                            <p class="mt-2 text-sm text-slate-600">
                                {{ item.body }}
                            </p>
                        </div>
                    </div>
                </div>
                <div class="relative isolate overflow-hidden rounded-3xl bg-gradient-to-b from-white via-[#f3f6ff] to-[#f7cfe1] p-6 shadow-xl">
                    <div class="absolute inset-0 bg-[radial-gradient(circle_at_30%_20%,rgba(76,122,216,0.18),transparent_35%),radial-gradient(circle_at_80%_0%,rgba(247,207,225,0.35),transparent_35%)]" />
                    <div class="relative space-y-6">
                        <div class="flex items-center justify-between rounded-2xl bg-white/80 p-4 shadow-lg shadow-[#b3d9ff]/30">
                            <div>
                                <p class="text-xs font-semibold text-[#4c7ad8]">Today</p>
                                <p class="text-lg font-semibold text-slate-900">Affirming steps</p>
                            </div>
                            <span class="rounded-full bg-[#f7cfe1] px-3 py-1 text-xs font-semibold text-[#9c3a6c]">Calm mode</span>
                        </div>
                        <div class="grid gap-3">
                            <div class="rounded-2xl border border-white/70 bg-white/80 p-4 shadow-sm shadow-[#b3d9ff]/30">
                                <p class="text-xs uppercase tracking-[0.2em] text-slate-500">Milestone</p>
                                <p class="text-base font-semibold text-slate-900">Name update paperwork ready</p>
                                <p class="mt-1 text-sm text-slate-600">Set a reminder to submit on Friday</p>
                            </div>
                            <div class="rounded-2xl border border-white/70 bg-white/80 p-4 shadow-sm shadow-[#b3d9ff]/30">
                                <p class="text-xs uppercase tracking-[0.2em] text-slate-500">Support</p>
                                <p class="text-base font-semibold text-slate-900">Voice session booked</p>
                                <p class="mt-1 text-sm text-slate-600">Thursday · 3:00 PM · Video</p>
                            </div>
                            <div class="rounded-2xl border border-white/70 bg-white/80 p-4 shadow-sm shadow-[#b3d9ff]/30">
                                <p class="text-xs uppercase tracking-[0.2em] text-slate-500">Community</p>
                                <p class="text-base font-semibold text-slate-900">Welcome circle RSVP</p>
                                <p class="mt-1 text-sm text-slate-600">Safe, moderated, and resource-rich</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <section id="services" class="space-y-6">
                <div class="flex items-center justify-between">
                    <div>
                        <p class="text-xs uppercase tracking-[0.2em] text-slate-600">Products & Services</p>
                        <h2 class="mt-2 text-3xl font-bold text-slate-900">Everything you need, calmly connected.</h2>
                    </div>
                    <span class="hidden rounded-full bg-[#e6f0ff] px-3 py-1 text-xs font-semibold text-[#4c7ad8] sm:inline-flex">
                        Baby blue • Baby pink • White
                    </span>
                </div>
                <div class="grid gap-6 md:grid-cols-2">
                    <article
                        v-for="service in services"
                        :key="service.title"
                        class="rounded-3xl border border-white/70 bg-white/80 p-6 shadow-lg shadow-[#b3d9ff]/30 transition hover:-translate-y-1 hover:shadow-[#4c7ad8]/40"
                    >
                        <div class="flex items-center justify-between">
                            <h3 class="text-xl font-semibold text-slate-900">{{ service.title }}</h3>
                            <span class="h-10 w-10 rounded-full bg-gradient-to-br from-[#b3d9ff] to-[#f7cfe1] shadow-inner shadow-white/60" />
                        </div>
                        <p class="mt-3 text-sm leading-relaxed text-slate-700">{{ service.detail }}</p>
                    </article>
                </div>
            </section>

            <section class="grid gap-6 rounded-3xl bg-white/80 p-8 shadow-[0_30px_80px_-55px_rgba(0,0,0,0.35)] ring-1 ring-white/70 lg:grid-cols-3">
                <div class="lg:col-span-1">
                    <p class="text-xs uppercase tracking-[0.2em] text-slate-600">Journey</p>
                    <h2 class="mt-2 text-3xl font-bold text-slate-900">A path designed around you.</h2>
                    <p class="mt-3 text-sm leading-relaxed text-slate-700">
                        Move at your pace. We keep your plan clear, gentle, and flexible, with just-in-time reminders and human support.
                    </p>
                </div>
                <div class="lg:col-span-2 grid gap-4">
                    <div
                        v-for="(step, index) in steps"
                        :key="step.label"
                        class="flex flex-col gap-2 rounded-2xl border border-[#e6f0ff] bg-[#f6f9ff] p-5 shadow-sm shadow-[#b3d9ff]/30 sm:flex-row sm:items-center sm:justify-between"
                    >
                        <div class="flex items-center gap-4">
                            <span class="flex h-10 w-10 items-center justify-center rounded-2xl bg-white text-sm font-semibold text-[#4c7ad8] shadow-inner shadow-white/80">
                                {{ index + 1 }}
                            </span>
                            <div>
                                <p class="text-sm font-semibold uppercase tracking-wide text-slate-800">{{ step.label }}</p>
                                <p class="text-sm text-slate-600">{{ step.copy }}</p>
                            </div>
                        </div>
                        <span class="rounded-full bg-white px-3 py-1 text-xs font-semibold text-[#9c3a6c] shadow-inner shadow-white/70">Gentle pace</span>
                    </div>
                </div>
            </section>

            <section id="about" class="grid gap-8 lg:grid-cols-2">
                <div class="space-y-4">
                    <p class="text-xs uppercase tracking-[0.2em] text-slate-600">About Us</p>
                    <h2 class="text-3xl font-bold text-slate-900">Why Safe Transitioning?</h2>
                    <p class="text-base leading-relaxed text-slate-700">
                        We are designers, clinicians, and peers building a space that protects your agency. Our promise is to keep things
                        simple, private, and compassionate—so every transition feels supported, not overwhelmed.
                    </p>
                    <div class="flex flex-wrap gap-3">
                        <span class="rounded-full bg-[#e6f0ff] px-3 py-2 text-xs font-semibold text-[#4c7ad8]">Privacy-first</span>
                        <span class="rounded-full bg-[#f7cfe1] px-3 py-2 text-xs font-semibold text-[#9c3a6c]">Trauma-informed</span>
                        <span class="rounded-full bg-white/80 px-3 py-2 text-xs font-semibold text-slate-700 shadow-sm">Live humans</span>
                    </div>
                </div>
                <div class="grid gap-4 sm:grid-cols-2">
                    <div class="rounded-3xl border border-white/70 bg-white/80 p-5 shadow-lg shadow-[#b3d9ff]/30">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-[#4c7ad8]">Inclusion</p>
                        <p class="mt-2 text-3xl font-bold text-slate-900">24/7</p>
                        <p class="text-sm text-slate-600">Care lines with affirming specialists.</p>
                    </div>
                    <div class="rounded-3xl border border-white/70 bg-white/80 p-5 shadow-lg shadow-[#b3d9ff]/30">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-[#9c3a6c]">Satisfaction</p>
                        <p class="mt-2 text-3xl font-bold text-slate-900">98%</p>
                        <p class="text-sm text-slate-600">Members who feel calmer after 30 days.</p>
                    </div>
                    <div class="rounded-3xl border border-white/70 bg-white/80 p-5 shadow-lg shadow-[#b3d9ff]/30">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-[#4c7ad8]">Community</p>
                        <p class="mt-2 text-3xl font-bold text-slate-900">12k</p>
                        <p class="text-sm text-slate-600">People welcomed into our support circles.</p>
                    </div>
                    <div class="rounded-3xl border border-white/70 bg-white/80 p-5 shadow-lg shadow-[#b3d9ff]/30">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-[#9c3a6c]">Care team</p>
                        <p class="mt-2 text-3xl font-bold text-slate-900">150+</p>
                        <p class="text-sm text-slate-600">Affirming clinicians, coaches, and advocates.</p>
                    </div>
                </div>
            </section>

            <section
                id="contact"
                class="grid gap-8 rounded-3xl bg-white/90 p-8 shadow-[0_30px_80px_-60px_rgba(0,0,0,0.4)] ring-1 ring-white/70 lg:grid-cols-2"
            >
                <div class="space-y-4">
                    <p class="text-xs uppercase tracking-[0.2em] text-slate-600">Contact Us</p>
                    <h2 class="text-3xl font-bold text-slate-900">Let’s build your plan together.</h2>
                    <p class="text-base leading-relaxed text-slate-700">
                        Tell us what you need—care coordination, document support, or just a calm space to start. We reply within one business day.
                    </p>
                    <div class="grid gap-3 sm:grid-cols-2">
                        <div
                            v-for="contact in contacts"
                            :key="contact.label"
                            class="rounded-2xl border border-[#e6f0ff] bg-[#f6f9ff] p-4 text-sm text-slate-700 shadow-sm shadow-[#b3d9ff]/30"
                        >
                            <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-600">{{ contact.label }}</p>
                            <p class="mt-1 font-semibold text-slate-900">{{ contact.value }}</p>
                        </div>
                    </div>
                </div>
                <form class="space-y-4 rounded-3xl border border-white/70 bg-white/80 p-6 shadow-lg shadow-[#b3d9ff]/40">
                    <div>
                        <label class="text-sm font-semibold text-slate-800">Name</label>
                        <input
                            type="text"
                            placeholder="How should we greet you?"
                            class="mt-2 w-full rounded-2xl border border-[#e6f0ff] bg-[#f6f9ff] px-4 py-3 text-sm text-slate-800 placeholder:text-slate-400 focus:border-[#4c7ad8] focus:ring-2 focus:ring-[#b3d9ff]/60"
                        />
                    </div>
                    <div>
                        <label class="text-sm font-semibold text-slate-800">Email</label>
                        <input
                            type="email"
                            placeholder="you@safetransitioning.com"
                            class="mt-2 w-full rounded-2xl border border-[#e6f0ff] bg-[#f6f9ff] px-4 py-3 text-sm text-slate-800 placeholder:text-slate-400 focus:border-[#4c7ad8] focus:ring-2 focus:ring-[#b3d9ff]/60"
                        />
                    </div>
                    <div>
                        <label class="text-sm font-semibold text-slate-800">How can we support?</label>
                        <textarea
                            rows="4"
                            placeholder="Share your goals, questions, or timing."
                            class="mt-2 w-full rounded-2xl border border-[#e6f0ff] bg-[#f6f9ff] px-4 py-3 text-sm text-slate-800 placeholder:text-slate-400 focus:border-[#4c7ad8] focus:ring-2 focus:ring-[#b3d9ff]/60"
                        />
                    </div>
                    <button
                        type="button"
                        class="w-full rounded-2xl bg-gradient-to-r from-[#4c7ad8] to-[#9c3a6c] px-4 py-3 text-sm font-semibold text-white shadow-xl shadow-[#4c7ad8]/30 transition hover:translate-y-[-1px]"
                    >
                        Send message
                    </button>
                    <p class="text-xs text-slate-500">We keep your details private. No spam, ever.</p>
                </form>
            </section>
        </main>

        <footer class="border-t border-white/60 bg-white/70 py-6 text-center text-sm text-slate-600">
            © {{ new Date().getFullYear() }} Safe Transitioning — Built with Laravel + Vue.
        </footer>
    </div>
</template>


