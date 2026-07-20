# TuitorPro
"use client";

import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import {
  GraduationCap,
  Users,
  Calendar,
  CreditCard,
  ArrowRight,
  Loader2,
  BookOpen,
  Clock,
} from "lucide-react";

export default function LandingPage() {
  const router = useRouter();
  const [mode, setMode] = useState<"landing" | "login" | "register">("landing");
  const [loading, setLoading] = useState(false);
  const [seeding, setSeeding] = useState(false);
  const [error, setError] = useState("");
  const [form, setForm] = useState({
    name: "",
    email: "",
    password: "",
    phone: "",
    subject: "",
  });

  useEffect(() => {
    fetch("/api/auth/me")
      .then((r) => r.json())
      .then((data) => {
        if (data.user) router.push("/dashboard");
      })
      .catch(() => {});
  }, [router]);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError("");

    const endpoint =
      mode === "login" ? "/api/auth/login" : "/api/auth/register";

    try {
      const res = await fetch(endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(form),
      });
      const data = await res.json();
      if (!res.ok) throw new Error(data.error);
      router.push("/dashboard");
    } catch (err: unknown) {
      const message = err instanceof Error ? err.message : "Something went wrong";
      setError(message);
    } finally {
      setLoading(false);
    }
  };

  const handleDemoLogin = async () => {
    setSeeding(true);
    setError("");
    try {
      // Seed first
      await fetch("/api/seed", { method: "POST" });
      // Then login
      const res = await fetch("/api/auth/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          email: "demo@tuitionpro.com",
          password: "demo123",
        }),
      });
      const data = await res.json();
      if (!res.ok) throw new Error(data.error);
      router.push("/dashboard");
    } catch (err: unknown) {
      const message = err instanceof Error ? err.message : "Something went wrong";
      setError(message);
    } finally {
      setSeeding(false);
    }
  };

  if (mode === "landing") {
    return (
      <div className="min-h-screen bg-gradient-to-br from-primary-600 via-primary-700 to-primary-900">
        {/* Header */}
        <header className="px-6 py-4">
          <div className="max-w-6xl mx-auto flex items-center justify-between">
            <div className="flex items-center gap-2">
              <div className="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center">
                <GraduationCap className="w-6 h-6 text-white" />
              </div>
              <span className="text-xl font-bold text-white">TuitionPro</span>
            </div>
            <div className="flex gap-3">
              <button
                onClick={() => setMode("login")}
                className="px-5 py-2.5 text-white/90 hover:text-white font-medium transition-colors"
              >
                Sign In
              </button>
              <button
                onClick={() => setMode("register")}
                className="px-5 py-2.5 bg-white text-primary-700 rounded-xl font-semibold hover:bg-white/90 transition-colors"
              >
                Get Started
              </button>
            </div>
          </div>
        </header>

        {/* Hero */}
        <section className="px-6 pt-16 pb-20">
          <div className="max-w-6xl mx-auto text-center">
            <div className="inline-flex items-center gap-2 bg-white/10 rounded-full px-4 py-2 mb-6">
              <span className="text-primary-200 text-sm font-medium">
                ✨ 100% Free • No Ads • Built for home tuition teachers
              </span>
            </div>
            <h1 className="text-4xl md:text-6xl font-extrabold text-white mb-6 leading-tight">
              Manage Your Tuitions
              <br />
              <span className="text-primary-200">Like a Pro</span>
            </h1>
            <p className="text-lg md:text-xl text-primary-100 max-w-2xl mx-auto mb-10">
              The all-in-one platform to manage your students, create batches,
              schedule classes, track attendance, and handle fee collection — all
              from one beautiful dashboard.
            </p>
            <div className="flex flex-col sm:flex-row gap-4 justify-center">
              <button
                onClick={handleDemoLogin}
                disabled={seeding}
                className="px-8 py-4 bg-white text-primary-700 rounded-xl font-bold text-lg hover:bg-white/90 transition-all shadow-lg hover:shadow-xl flex items-center justify-center gap-2 disabled:opacity-70"
              >
                {seeding ? (
                  <Loader2 className="w-5 h-5 spinner" />
                ) : (
                  <ArrowRight className="w-5 h-5" />
                )}
                {seeding ? "Setting up demo..." : "Try Demo Account"}
              </button>
              <button
                onClick={() => setMode("register")}
                className="px-8 py-4 bg-white/10 text-white rounded-xl font-bold text-lg hover:bg-white/20 transition-all border border-white/20"
              >
                Start Free Forever
              </button>
            </div>
            {error && (
              <p className="mt-4 text-red-200 text-sm">{error}</p>
            )}
          </div>
        </section>

        {/* Features */}
        <section className="px-6 py-16 bg-white/5">
          <div className="max-w-6xl mx-auto">
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
              {[
                {
                  icon: Users,
                  title: "Student Management",
                  desc: "Track 25+ students with parent contacts, grades, and fee details",
                },
                {
                  icon: BookOpen,
                  title: "Batch Organization",
                  desc: "Group students into batches by grade and subject for easy management",
                },
                {
                  icon: Clock,
                  title: "Smart Timetable",
                  desc: "Plan your weekly schedule with batch-linked time slots",
                },
                {
                  icon: CreditCard,
                  title: "Fee Tracking",
                  desc: "Monitor payments, send reminders, and track collection status",
                },
              ].map((f, i) => (
                <div
                  key={i}
                  className="bg-white/10 backdrop-blur-sm rounded-2xl p-6 border border-white/10"
                >
                  <div className="w-12 h-12 bg-white/20 rounded-xl flex items-center justify-center mb-4">
                    <f.icon className="w-6 h-6 text-white" />
                  </div>
                  <h3 className="text-lg font-bold text-white mb-2">
                    {f.title}
                  </h3>
                  <p className="text-primary-200 text-sm">{f.desc}</p>
                </div>
              ))}
            </div>
          </div>
        </section>

        {/* Free Banner */}
        <section className="px-6 py-12">
          <div className="max-w-3xl mx-auto text-center">
            <div className="bg-white/10 backdrop-blur-sm rounded-2xl p-8 border border-white/10">
              <h2 className="text-2xl font-bold text-white mb-3">
                🎁 Completely Free, Forever
              </h2>
              <p className="text-primary-100 mb-4">
                No hidden charges. No premium tiers. No ads. We believe every teacher 
                deserves access to great tools without worrying about costs.
              </p>
              <div className="flex flex-wrap justify-center gap-4 text-sm text-primary-200">
                <span className="flex items-center gap-1">✓ Unlimited Students</span>
                <span className="flex items-center gap-1">✓ Unlimited Batches</span>
                <span className="flex items-center gap-1">✓ All Features Included</span>
                <span className="flex items-center gap-1">✓ No Credit Card Required</span>
              </div>
            </div>
          </div>
        </section>

        {/* Footer */}
        <footer className="px-6 py-8 border-t border-white/10">
          <div className="max-w-6xl mx-auto text-center text-primary-200 text-sm">
            <p>© 2025 TuitionPro. Built with ❤️ for teachers who make a difference.</p>
            <p className="mt-2 text-primary-300/70">Free and open for all educators.</p>
          </div>
        </footer>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-primary-600 via-primary-700 to-primary-900 flex items-center justify-center p-4">
      <div className="w-full max-w-md">
        <div className="text-center mb-8">
          <div className="flex items-center justify-center gap-2 mb-2">
            <div className="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center">
              <GraduationCap className="w-6 h-6 text-white" />
            </div>
            <span className="text-2xl font-bold text-white">TuitionPro</span>
          </div>
        </div>

        <div className="bg-white rounded-2xl shadow-2xl p-8 animate-fadeIn">
          <h2 className="text-2xl font-bold text-slate-900 mb-1">
            {mode === "login" ? "Welcome back!" : "Create your free account"}
          </h2>
          <p className="text-slate-500 mb-6">
            {mode === "login"
              ? "Sign in to manage your tuitions"
              : "100% free, forever. No credit card needed."}
          </p>

          {error && (
            <div className="bg-danger-50 text-danger-600 px-4 py-3 rounded-xl text-sm mb-4">
              {error}
            </div>
          )}

          <form onSubmit={handleSubmit} className="space-y-4">
            {mode === "register" && (
              <div>
                <label className="block text-sm font-medium text-slate-700 mb-1">
                  Full Name
                </label>
                <input
                  type="text"
                  required
                  value={form.name}
                  onChange={(e) => setForm({ ...form, name: e.target.value })}
                  className="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-primary-500 focus:border-transparent outline-none transition-all"
                  placeholder="e.g. Priya Sharma"
                />
              </div>
            )}

            <div>
              <label className="block text-sm font-medium text-slate-700 mb-1">
                Email
              </label>
              <input
                type="email"
                required
                value={form.email}
                onChange={(e) => setForm({ ...form, email: e.target.value })}
                className="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-primary-500 focus:border-transparent outline-none transition-all"
                placeholder="you@example.com"
              />
            </div>

            <div>
              <label className="block text-sm font-medium text-slate-700 mb-1">
                Password
              </label>
              <input
                type="password"
                required
                value={form.password}
                onChange={(e) => setForm({ ...form, password: e.target.value })}
                className="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-primary-500 focus:border-transparent outline-none transition-all"
                placeholder="••••••••"
              />
            </div>

            <button
              type="submit"
              disabled={loading}
              className="w-full py-3 bg-primary-600 text-white rounded-xl font-semibold hover:bg-primary-700 transition-colors flex items-center justify-center gap-2 disabled:opacity-70"
            >
              {loading ? (
                <Loader2 className="w-5 h-5 spinner" />
              ) : null}
              {mode === "login" ? "Sign In" : "Create Account"}
            </button>
          </form>

          <div className="mt-4 text-center">
            <button
              onClick={handleDemoLogin}
              disabled={seeding}
              className="text-sm text-primary-600 hover:text-primary-700 font-medium flex items-center justify-center gap-1 mx-auto"
            >
              {seeding ? (
                <Loader2 className="w-4 h-4 spinner" />
              ) : null}
              {seeding ? "Setting up..." : "Try Demo Account →"}
            </button>
          </div>

          <div className="mt-6 pt-6 border-t border-slate-100 text-center text-sm text-slate-500">
            {mode === "login" ? (
              <>
                Don&apos;t have an account?{" "}
                <button
                  onClick={() => {
                    setMode("register");
                    setError("");
                  }}
                  className="text-primary-600 font-semibold hover:text-primary-700"
                >
                  Sign up
                </button>
              </>
            ) : (
              <>
                Already have an account?{" "}
                <button
                  onClick={() => {
                    setMode("login");
                    setError("");
                  }}
                  className="text-primary-600 font-semibold hover:text-primary-700"
                >
                  Sign in
                </button>
              </>
            )}
          </div>
        </div>

        <button
          onClick={() => setMode("landing")}
          className="mt-6 text-white/70 hover:text-white text-sm mx-auto block"
        >
          ← Back to home
        </button>
      </div>
    </div>
  );
}

