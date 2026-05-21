# EDITS
import { useEffect, useState } from 'react'

export default function InviteLandingPage() {
  const [members, setMembers] = useState([])
  const [form, setForm] = useState({ name: '', email: '' })
  const [loading, setLoading] = useState(false)
  const [success, setSuccess] = useState(false)

  useEffect(() => {
    fetchMembers()
  }, [])

  async function fetchMembers() {
    try {
      const res = await fetch('https://YOUR_SUPABASE_URL/rest/v1/waitlist?select=*', {
        headers: {
          apikey: 'YOUR_SUPABASE_ANON_KEY',
          Authorization: 'Bearer YOUR_SUPABASE_ANON_KEY',
        },
      })

      const data = await res.json()
      setMembers(data)
    } catch (err) {
      console.log(err)
    }
  }

  async function handleSubmit(e) {
    e.preventDefault()
    setLoading(true)

    try {
      await fetch('https://YOUR_SUPABASE_URL/rest/v1/waitlist', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          apikey: 'YOUR_SUPABASE_ANON_KEY',
          Authorization: 'Bearer YOUR_SUPABASE_ANON_KEY',
          Prefer: 'return=minimal',
        },
        body: JSON.stringify({
          name: form.name,
          email: form.email,
        }),
      })

      setSuccess(true)
      setForm({ name: '', email: '' })
      fetchMembers()
    } catch (err) {
      console.log(err)
    }

    setLoading(false)
  }

  return (
    <div className="min-h-screen bg-black text-white overflow-hidden relative">
      <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_right,#7c3aed33,transparent_35%),radial-gradient(circle_at_bottom_left,#06b6d433,transparent_35%)]" />

      <nav className="relative z-10 flex items-center justify-between px-8 py-6 border-b border-white/10 backdrop-blur-md">
        <h1 className="text-2xl font-black tracking-[0.25em]">HUNDREDFOLD</h1>

        <a
          href="#signup"
          className="px-5 py-2 rounded-full bg-white text-black font-semibold hover:scale-105 transition-transform duration-300"
        >
          Join Waitlist
        </a>
      </nav>

      <section className="relative z-10 flex flex-col items-center justify-center text-center px-6 py-28">
        <div className="animate-pulse mb-6 px-4 py-1 rounded-full border border-white/20 bg-white/5 text-sm tracking-widest uppercase">
          Exclusive Invitation
        </div>

        <h2 className="text-5xl md:text-7xl font-black leading-tight max-w-5xl">
          The Future Starts <span className="text-violet-400">With You</span>
        </h2>

        <p className="mt-6 text-gray-300 max-w-2xl text-lg leading-relaxed">
          Join a private community built for creators, visionaries, and innovators.
        </p>

        <div
          id="signup"
          className="mt-14 w-full max-w-xl rounded-3xl border border-white/10 bg-white/5 backdrop-blur-2xl p-8 shadow-2xl hover:scale-[1.02] transition-all duration-500"
        >
          <h3 className="text-2xl font-semibold mb-6">Reserve Your Spot</h3>

          <form className="space-y-5" onSubmit={handleSubmit}>
            <input
              type="text"
              placeholder="Your Name"
              value={form.name}
              onChange={(e) => setForm({ ...form, name: e.target.value })}
              className="w-full px-5 py-4 rounded-2xl bg-black/40 border border-white/10 focus:border-violet-400 outline-none transition-all"
              required
            />

            <input
              type="email"
              placeholder="Email Address"
              value={form.email}
              onChange={(e) => setForm({ ...form, email: e.target.value })}
              className="w-full px-5 py-4 rounded-2xl bg-black/40 border border-white/10 focus:border-cyan-400 outline-none transition-all"
              required
            />

            <button
              type="submit"
              disabled={loading}
              className="w-full py-4 rounded-2xl bg-gradient-to-r from-violet-500 to-cyan-400 text-black font-bold text-lg hover:scale-[1.03] active:scale-95 transition-all duration-300 shadow-lg shadow-violet-500/30"
            >
              {loading ? 'Joining...' : 'Join The Waitlist'}
            </button>
          </form>

          {success && (
            <div className="mt-5 p-4 rounded-2xl bg-green-500/20 border border-green-500/30 text-green-300">
              Successfully added to the waitlist.
            </div>
          )}
        </div>
      </section>

      <section className="relative z-10 px-6 pb-20">
        <div className="max-w-6xl mx-auto">
          <div className="flex items-center justify-between mb-8">
            <h3 className="text-3xl font-bold">Live Members</h3>
            <span className="text-gray-400">{members.length} Joined</span>
          </div>

          <div className="grid md:grid-cols-3 gap-6">
            {members.map((member, index) => (
              <div
                key={index}
                className="rounded-3xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl hover:bg-white/10 transition-all duration-500 hover:-translate-y-2"
              >
                <div className="flex items-center gap-4">
                  <div className="w-14 h-14 rounded-full bg-gradient-to-br from-violet-500 to-cyan-400 flex items-center justify-center font-bold text-black text-lg">
                    {member.name?.charAt(0)}
                  </div>

                  <div>
                    <h4 className="font-semibold text-lg">{member.name}</h4>
                    <p className="text-gray-400 text-sm">Early Access Member</p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      <footer className="relative z-10 border-t border-white/10 py-6 text-center text-gray-500 text-sm backdrop-blur-md">
        © 2026 HUNDREDFOLD — Crafted for the next generation.
      </footer>
    </div>
  )
}

/*
===========================
FULL DEPLOYMENT GUIDE
===========================

1. CREATE DATABASE
- Go to https://supabase.com
- Create project
- Create table called: waitlist

Columns:
- id (int8, primary key)
- created_at (timestamp)
- name (text)
- email (text)

2. ENABLE API
- Copy your:
  - Project URL
  - anon public key

3. REPLACE:
- YOUR_SUPABASE_URL
- YOUR_SUPABASE_ANON_KEY

4. DEPLOY WEBSITE
- Push project to GitHub
- Go to https://vercel.com
- Import GitHub repository
- Click Deploy

5. CUSTOM DOMAIN
- Buy domain from:
  - https://namecheap.com
  - https://godaddy.com

- Add domain inside Vercel dashboard

6. ADMIN DASHBOARD
You can view all signups directly inside Supabase Table Editor.

7. OPTIONAL UPGRADES
- Email verification
- Discord invites
- Referral rewards
- Animated page transitions
- Framer Motion
- AI chatbot
- OTP login
- QR invite system
*/
