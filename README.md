# Pearl-smile-dental-clinic
import { createFileRoute } from "@tanstack/react-router";
import {
  ArrowLeft,
  Award,
  Clock,
  GraduationCap,
  HeartPulse,
  MapPin,
  Phone,
  Quote,
  ShieldCheck,
  Smile,
  Sparkles,
  Star,
  Stethoscope,
  Baby,
  Gem,
  AlignCenter,
} from "lucide-react";
import type { ReactNode } from "react";

import heroImage from "@/assets/hero-clinic.jpg";
import doctorImage from "@/assets/doctor.jpg";
import { clinic, mapEmbedUrl, whatsappLink } from "@/config/clinic";

const title = `${clinic.name} | ${clinic.tagline}`;
const description =
  "عيادة أسنان فاخرة تقدم تجميل وزراعة وتقويم الأسنان بأحدث التقنيات وعلى يد نخبة من الأطباء. احجز موعدك عبر واتساب.";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title },
      { name: "description", content: description },
      { property: "og:title", content: title },
      { property: "og:description", content: description },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const navLinks = [
  { href: "#services", label: "خدماتنا" },
  { href: "#doctor", label: "الطبيب" },
  { href: "#testimonials", label: "آراء المرضى" },
  { href: "#location", label: "الموقع" },
];

const services = [
  {
    icon: Sparkles,
    name: "تبييض الأسنان",
    text: "ابتسامة أكثر إشراقاً في جلسة واحدة بتقنيات آمنة ولطيفة على المينا.",
  },
  {
    icon: Gem,
    name: "ابتسامة هوليوود",
    text: "قشور خزفية مصممة رقمياً لتناسب ملامح وجهك بدقة متناهية.",
  },
  {
    icon: ShieldCheck,
    name: "زراعة الأسنان",
    text: "زرعات عالية الجودة تعيد لك وظيفة وجمال أسنانك الطبيعية.",
  },
  {
    icon: AlignCenter,
    name: "تقويم الأسنان",
    text: "تقويم شفاف ومعدني بخطة علاج واضحة ومتابعة دورية دقيقة.",
  },
  {
    icon: HeartPulse,
    name: "علاج العصب والحشوات",
    text: "علاج دقيق تحت المجهر وحشوات تجميلية بلون أسنانك الطبيعي.",
  },
  {
    icon: Baby,
    name: "طب أسنان الأطفال",
    text: "رعاية حانية في أجواء مريحة تجعل زيارة طفلك تجربة ممتعة.",
  },
];

const stats = [
  { value: "+15", label: "سنة من الخبرة" },
  { value: "+8,000", label: "ابتسامة سعيدة" },
  { value: "4.9", label: "تقييم المرضى" },
];

const testimonials = [
  {
    name: "سارة م.",
    treatment: "ابتسامة هوليوود",
    text: "تجربة راقية من أول اتصال حتى آخر جلسة. النتيجة طبيعية جداً وفاقت كل توقعاتي.",
  },
  {
    name: "أمين ب.",
    treatment: "زراعة الأسنان",
    text: "كنت متخوفاً من الزراعة، لكن الطبيب شرح لي كل خطوة ولم أشعر بأي ألم. شكراً لكم.",
  },
  {
    name: "ليلى ك.",
    treatment: "طب أسنان الأطفال",
    text: "ابني صار يطلب الذهاب إلى العيادة! طاقم لطيف ومكان نظيف وأنيق للغاية.",
  },
];

const credentials = [
  { icon: GraduationCap, text: "دكتوراه في جراحة وتجميل الأسنان" },
  { icon: Award, text: "عضو الجمعية الدولية لزراعة الأسنان" },
  { icon: Stethoscope, text: "أكثر من 15 سنة من الممارسة السريرية" },
];

function WhatsAppIcon({ className }: { className?: string }) {
  return (
    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" className={className}>
      <path d="M17.47 14.38c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.16-.17.2-.35.22-.64.07-.3-.15-1.26-.46-2.4-1.48-.88-.79-1.48-1.76-1.65-2.06-.17-.3-.02-.46.13-.6.13-.14.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.03-.52-.07-.15-.67-1.61-.91-2.2-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.8.37-.27.3-1.04 1.02-1.04 2.48s1.07 2.88 1.21 3.07c.15.2 2.1 3.2 5.08 4.49.71.3 1.26.49 1.7.63.71.22 1.36.19 1.87.12.57-.09 1.76-.72 2-1.41.25-.7.25-1.29.18-1.42-.08-.12-.27-.2-.57-.35zM12.05 21.79h-.01a9.87 9.87 0 0 1-5.03-1.38l-.36-.21-3.74.98 1-3.65-.24-.37a9.86 9.86 0 0 1-1.51-5.26c0-5.45 4.44-9.88 9.9-9.88 2.64 0 5.12 1.03 6.99 2.9a9.82 9.82 0 0 1 2.89 6.99c0 5.45-4.44 9.88-9.89 9.88zm8.41-18.3A11.82 11.82 0 0 0 12.05 0C5.5 0 .16 5.34.16 11.89c0 2.1.55 4.14 1.59 5.95L.06 24l6.3-1.65a11.88 11.88 0 0 0 5.68 1.45h.01c6.55 0 11.89-5.34 11.89-11.89 0-3.18-1.24-6.17-3.48-8.42z" />
    </svg>
  );
}

function WhatsAppButton({
  children,
  size = "lg",
  tone = "primary",
}: {
  children: ReactNode;
  size?: "sm" | "lg";
  tone?: "primary" | "light";
}) {
  const sizes = size === "lg" ? "h-14 px-8 text-base" : "h-11 px-5 text-sm";
  const tones =
    tone === "primary"
      ? "bg-gradient-teal text-primary-foreground shadow-elegant hover:brightness-110"
      : "bg-background text-primary-deep shadow-soft hover:bg-secondary";
  return (
    <a
      href={whatsappLink()}
      target="_blank"
      rel="noopener noreferrer"
      className={`inline-flex shrink-0 items-center justify-center gap-2.5 rounded-full font-bold transition-all duration-300 hover:-translate-y-0.5 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring ${sizes} ${tones}`}
    >
      <WhatsAppIcon className={size === "lg" ? "size-5" : "size-4"} />
      {children}
    </a>
  );
}

function Logo() {
  return (
    <a href="#top" className="flex min-w-0 items-center gap-3">
      <span className="grid size-11 shrink-0 place-items-center rounded-2xl bg-gradient-teal text-primary-foreground shadow-soft">
        <Smile className="size-5" />
      </span>
      <span className="min-w-0 leading-tight">
        <span className="block truncate font-display text-lg font-bold text-primary-deep">
          {clinic.shortName}
        </span>
        <span className="block truncate text-xs text-muted-foreground">{clinic.tagline}</span>
      </span>
    </a>
  );
}

function SectionHeading({
  eyebrow,
  title: heading,
  text,
}: {
  eyebrow: string;
  title: string;
  text?: string;
}) {
  return (
    <div className="mx-auto max-w-2xl text-center">
      <p className="inline-flex items-center gap-3 text-sm font-bold tracking-wide text-primary">
        <span className="h-px w-8 bg-gold" />
        {eyebrow}
        <span className="h-px w-8 bg-gold" />
      </p>
      <h2 className="mt-4 text-3xl font-bold text-primary-deep sm:text-4xl">{heading}</h2>
      {text ? <p className="mt-4 text-lg text-muted-foreground">{text}</p> : null}
    </div>
  );
}

function Index() {
  return (
    <div id="top" className="min-h-screen overflow-x-clip bg-background">
      <header className="sticky top-0 z-50 border-b border-border/60 bg-background/85 backdrop-blur-md">
        <div className="mx-auto flex h-20 max-w-6xl items-center justify-between gap-4 px-5">
          <Logo />
          <nav className="hidden items-center gap-8 md:flex" aria-label="التنقل الرئيسي">
            {navLinks.map((link) => (
              <a
                key={link.href}
                href={link.href}
                className="text-sm font-medium text-foreground/75 transition-colors hover:text-primary"
              >
                {link.label}
              </a>
            ))}
          </nav>
          <WhatsAppButton size="sm">احجز الآن</WhatsAppButton>
        </div>
      </header>

      <main>
        {/* Hero */}
        <section className="relative bg-gradient-soft">
          <div
            aria-hidden="true"
            className="pointer-events-none absolute -top-24 start-[-10%] size-[28rem] rounded-full bg-primary-glow/20 blur-3xl"
          />
          <div className="relative mx-auto grid max-w-6xl items-center gap-14 px-5 py-16 lg:grid-cols-2 lg:py-24">
            <div>
              <p className="inline-flex items-center gap-2 rounded-full border border-border bg-background px-4 py-1.5 text-sm font-medium text-primary shadow-soft">
                <Sparkles className="size-4 text-gold" />
                رعاية فاخرة لابتسامتك
              </p>
              <h1 className="mt-6 text-4xl font-bold text-primary-deep sm:text-5xl lg:text-6xl">
                ابتسامة تليق بك،
                <span className="block bg-gradient-teal bg-clip-text text-transparent">
                  بعناية لا تُضاهى
                </span>
              </h1>
              <p className="mt-6 max-w-xl text-lg text-muted-foreground">
                في {clinic.name} نجمع بين أحدث تقنيات طب الأسنان ولمسة إنسانية دافئة، لنمنحك تجربة
                علاجية هادئة ونتائج تدوم.
              </p>
              <div className="mt-9 flex flex-wrap items-center gap-4">
                <WhatsAppButton>احجز عبر واتساب</WhatsAppButton>
                <a
                  href="#services"
                  className="inline-flex h-14 items-center gap-2 rounded-full border border-border bg-background px-7 font-bold text-primary-deep transition-colors hover:bg-secondary"
                >
                  اكتشف خدماتنا
                  <ArrowLeft className="size-4" />
                </a>
              </div>
              <dl className="mt-12 grid max-w-lg grid-cols-3 gap-4 border-t border-border pt-8">
                {stats.map((stat) => (
                  <div key={stat.label}>
                    <dt className="sr-only">{stat.label}</dt>
                    <dd className="text-right font-display text-3xl font-bold text-primary" dir="ltr">
                      {stat.value}
                    </dd>
                    <dd className="mt-1 text-sm text-muted-foreground">{stat.label}</dd>
                  </div>
                ))}
              </dl>
            </div>

            <div className="relative mx-auto w-full max-w-md lg:max-w-none">
              <div
                aria-hidden="true"
                className="absolute -inset-3 -z-0 rounded-[2.5rem] border border-gold/50"
              />
              <img
                src={heroImage}
                alt="غرفة علاج حديثة وأنيقة داخل العيادة"
                width={1024}
                height={1280}
                fetchPriority="high"
                className="relative aspect-[4/5] w-full rounded-[2rem] object-cover shadow-elegant"
              />
              <div className="absolute -bottom-6 start-4 flex items-center gap-3 rounded-2xl bg-background p-4 shadow-elegant sm:-start-6">
                <span className="grid size-12 shrink-0 place-items-center rounded-xl bg-secondary text-primary">
                  <ShieldCheck className="size-6" />
                </span>
                <div className="leading-snug">
                  <p className="font-bold text-primary-deep">تعقيم بمعايير عالمية</p>
                  <p className="text-sm text-muted-foreground">سلامتك أولويتنا</p>
                </div>
              </div>
              <div className="absolute top-6 -end-2 flex items-center gap-2 rounded-full bg-background px-4 py-2 shadow-elegant sm:-end-5">
                <Star className="size-4 fill-gold text-gold" />
                <span className="text-sm font-bold text-primary-deep">4.9 تقييم المرضى</span>
              </div>
            </div>
          </div>
        </section>

        {/* Services */}
        <section id="services" className="mx-auto max-w-6xl px-5 py-24">
          <SectionHeading
            eyebrow="خدماتنا"
            title="كل ما تحتاجه ابتسامتك في مكان واحد"
            text="خطط علاجية مصممة خصيصاً لك، بأدوات دقيقة ومواد من أرقى المصنّعين."
          />
          <div className="mt-14 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            {services.map((service) => (
              <article
                key={service.name}
                className="group rounded-3xl border border-border bg-card p-8 transition-all duration-300 hover:-translate-y-1 hover:border-primary-glow hover:shadow-elegant"
              >
                <span className="grid size-14 place-items-center rounded-2xl bg-secondary text-primary transition-colors duration-300 group-hover:bg-gradient-teal group-hover:text-primary-foreground">
                  <service.icon className="size-6" />
                </span>
                <h3 className="mt-6 text-xl font-bold text-primary-deep">{service.name}</h3>
                <p className="mt-3 text-muted-foreground">{service.text}</p>
              </article>
            ))}
          </div>
        </section>

        {/* Doctor */}
        <section id="doctor" className="bg-surface">
          <div className="mx-auto grid max-w-6xl items-center gap-14 px-5 py-24 lg:grid-cols-[5fr_6fr]">
            <div className="relative mx-auto w-full max-w-sm lg:max-w-none">
              <div
                aria-hidden="true"
                className="absolute inset-0 translate-x-4 translate-y-4 rounded-[2rem] bg-gradient-teal opacity-90"
              />
              <img
                src={doctorImage}
                alt={clinic.doctor.name}
                width={1024}
                height={1280}
                loading="lazy"
                className="relative aspect-[4/5] w-full rounded-[2rem] object-cover"
              />
            </div>
            <div>
              <p className="inline-flex items-center gap-3 text-sm font-bold text-primary">
                <span className="h-px w-8 bg-gold" />
                تعرّف على طبيبك
              </p>
              <h2 className="mt-4 text-3xl font-bold text-primary-deep sm:text-4xl">
                {clinic.doctor.name}
              </h2>
              <p className="mt-2 text-lg font-medium text-primary">{clinic.doctor.title}</p>
              <p className="mt-6 text-lg text-muted-foreground">
                يؤمن الدكتور كريم بأن كل ابتسامة قصة فريدة. لذلك يبدأ كل علاج بالإصغاء إليك، ثم يضع
                خطة واضحة تجمع بين الدقة الطبية والحس الجمالي، لتغادر العيادة وأنت واثق من ابتسامتك.
              </p>
              <ul className="mt-8 space-y-4">
                {credentials.map((item) => (
                  <li key={item.text} className="flex items-center gap-4">
                    <span className="grid size-11 shrink-0 place-items-center rounded-xl bg-background text-primary shadow-soft">
                      <item.icon className="size-5" />
                    </span>
                    <span className="font-medium text-foreground">{item.text}</span>
                  </li>
                ))}
              </ul>
              <div className="mt-10">
                <WhatsAppButton>احجز استشارتك مع الطبيب</WhatsAppButton>
              </div>
            </div>
          </div>
        </section>

        {/* Testimonials */}
        <section id="testimonials" className="mx-auto max-w-6xl px-5 py-24">
          <SectionHeading
            eyebrow="آراء المرضى"
            title="ثقة نعتز بها"
            text="كلمات من مرضانا تلخّص ما نسعى إليه كل يوم."
          />
          <div className="mt-14 grid gap-6 md:grid-cols-3">
            {testimonials.map((item) => (
              <figure
                key={item.name}
                className="flex flex-col rounded-3xl border border-border bg-card p-8 shadow-soft"
              >
                <Quote className="size-9 text-primary-glow" />
                <div className="mt-4 flex gap-1" aria-label="تقييم 5 من 5">
                  {[0, 1, 2, 3, 4].map((i) => (
                    <Star key={i} className="size-4 fill-gold text-gold" />
                  ))}
                </div>
                <blockquote className="mt-4 flex-1 text-lg text-foreground/85">{item.text}</blockquote>
                <figcaption className="mt-6 flex items-center gap-3 border-t border-border pt-6">
                  <span className="grid size-11 shrink-0 place-items-center rounded-full bg-secondary font-display font-bold text-primary">
                    {item.name.charAt(0)}
                  </span>
                  <span className="leading-snug">
                    <span className="block font-bold text-primary-deep">{item.name}</span>
                    <span className="block text-sm text-muted-foreground">{item.treatment}</span>
                  </span>
                </figcaption>
              </figure>
            ))}
          </div>
        </section>

        {/* Booking band */}
        <section className="px-5 pb-24">
          <div className="relative mx-auto max-w-6xl overflow-hidden rounded-[2.5rem] bg-gradient-teal px-8 py-16 text-center text-primary-foreground shadow-elegant sm:px-16">
            <div
              aria-hidden="true"
              className="absolute -top-20 -end-20 size-72 rounded-full border border-primary-foreground/20"
            />
            <div
              aria-hidden="true"
              className="absolute -bottom-28 -start-16 size-80 rounded-full border border-primary-foreground/15"
            />
            <h2 className="relative text-3xl font-bold sm:text-4xl">جاهز لابتسامة جديدة؟</h2>
            <p className="relative mx-auto mt-4 max-w-xl text-lg text-primary-foreground/85">
              راسلنا على واتساب وسنحدد لك أقرب موعد يناسبك خلال دقائق.
            </p>
            <div className="relative mt-9">
              <WhatsAppButton tone="light">احجز عبر واتساب</WhatsAppButton>
            </div>
          </div>
        </section>
      </main>

      {/* Footer */}
      <footer id="location" className="bg-primary-deep text-primary-foreground">
        <div className="mx-auto grid max-w-6xl gap-12 px-5 py-20 lg:grid-cols-2">
          <div>
            <div className="flex items-center gap-3">
              <span className="grid size-11 shrink-0 place-items-center rounded-2xl bg-primary-foreground/10">
                <Smile className="size-5" />
              </span>
              <div className="leading-tight">
                <p className="font-display text-xl font-bold">{clinic.name}</p>
                <p className="text-sm text-primary-foreground/70">{clinic.tagline}</p>
              </div>
            </div>
            <h2 className="mt-10 text-2xl font-bold">زورونا في العيادة</h2>
            <ul className="mt-6 space-y-5">
              <li className="flex items-start gap-4">
                <MapPin className="mt-1 size-5 shrink-0 text-primary-glow" />
                <span>{clinic.address}</span>
              </li>
              <li className="flex items-start gap-4">
                <Phone className="mt-1 size-5 shrink-0 text-primary-glow" />
                <a
                  href={whatsappLink()}
                  target="_blank"
                  rel="noopener noreferrer"
                  dir="ltr"
                  className="transition-colors hover:text-primary-glow"
                >
                  {clinic.phoneDisplay}
                </a>
              </li>
              <li className="flex items-start gap-4">
                <Clock className="mt-1 size-5 shrink-0 text-primary-glow" />
                <div className="space-y-1">
                  {clinic.hours.map((row) => (
                    <p key={row.days}>
                      <span className="font-bold">{row.days}:</span> {row.time}
                    </p>
                  ))}
                </div>
              </li>
            </ul>
            <div className="mt-9">
              <WhatsAppButton tone="light">احجز عبر واتساب</WhatsAppButton>
            </div>
          </div>
          <div className="overflow-hidden rounded-3xl border border-primary-foreground/15 shadow-elegant">
            <iframe
              title={`موقع ${clinic.name} على الخريطة`}
              src={mapEmbedUrl()}
              loading="lazy"
              referrerPolicy="no-referrer-when-downgrade"
              className="h-80 w-full border-0 lg:h-full lg:min-h-96"
            />
          </div>
        </div>
        <div className="border-t border-primary-foreground/10">
          <p className="mx-auto max-w-6xl px-5 py-6 text-center text-sm text-primary-foreground/60">
            © {clinic.name}. جميع الحقوق محفوظة.
          </p>
        </div>
      </footer>
    </div>
  );
}
