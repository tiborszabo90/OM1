<script setup>
import { ref, watch, nextTick, onMounted, inject } from 'vue'

const props = defineProps({
  initialPrompt: {
    type: String,
    default: ''
  },
  visible: {
    type: Boolean,
    default: false
  }
})

const selectedDomain = inject('selectedDomain')

const emit = defineEmits(['close'])

const messages = ref([])
const userInput = ref('')
const isTyping = ref(false)
const chatContainer = ref(null)
const questionIndex = ref(0)

// Track if a template is selected (to show dummy website preview)
const selectedTemplate = ref(null)
const showPreview = ref(false)

// Campaign creation flow
const campaignCreationStarted = ref(false)
const currentStep = ref(1)
const selectedDevice = ref('desktop')

const campaignSteps = [
  { id: 1, name: 'Template', completed: false },
  { id: 2, name: 'Design', completed: false },
  { id: 3, name: 'Targeting', completed: false },
  { id: 4, name: 'Review', completed: false }
]

// Flow type: 'usecase', 'theme', or 'campaign_improvement'
const flowType = ref(null)
const showThemes = ref(false)
const showCampaignList = ref(false)

// Visual style themes for popup creation (first step) - 8 themes
const themeLibrary = [
  { name: 'Branded', icon: 'uil-layer-group', description: 'Clean default style', color: '#DC0070', bgColor: '#ffffff', textColor: '#DC0070', accentColor: '#DC0070', buttonColor: '#DC0070', buttonTextColor: '#ffffff' },
  { name: 'Branded Inverse', icon: 'uil-moon', description: 'Dark mode default', color: '#DC0070', bgColor: '#DC0070', textColor: '#ffffff', accentColor: '#DC0070', buttonColor: '#ffffff', buttonTextColor: '#DC0070' },
  { name: 'Black Friday', icon: 'uil-tag-alt', description: 'High-converting deals', color: '#1a1a1a', bgColor: '#1a1a1a', textColor: '#ffffff', accentColor: '#FFD700', buttonColor: '#FFD700', buttonTextColor: '#1a1a1a', fontFamily: '"Bebas Neue", sans-serif', borderRadius: '0' },
  { name: 'Christmas', icon: 'uil-gift', description: 'Festive holiday style', color: '#c41e3a', bgColor: '#c41e3a', textColor: '#ffffff', accentColor: '#2d5a27', buttonColor: '#2d5a27', buttonTextColor: '#ffffff', fontFamily: '"Mountains of Christmas", cursive' },
  { name: 'Essential', icon: 'uil-star', description: 'Timeless classic look', color: '#DC0070', bgColor: '#f7fafc', textColor: '#DC0070', accentColor: '#4a5568', buttonColor: 'transparent', buttonTextColor: '#DC0070', buttonBorderColor: '#DC0070', borderRadius: '0' },
  { name: 'Pure', icon: 'uil-brightness', description: 'Light and airy style', color: '#1a1a1a', bgColor: '#ffffff', textColor: '#1a1a1a', accentColor: '#a0aec0', buttonColor: '#DC0070', buttonTextColor: '#ffffff' },
  { name: 'Minimalist', icon: 'uil-square-full', description: 'Clean and simple', color: '#1a1a1a', bgColor: '#1a1a1a', textColor: '#ffffff', accentColor: '#607d8b', buttonColor: '#ffffff', buttonTextColor: '#1a1a1a', fontFamily: '"Roboto", sans-serif', fontWeight: '300' },
  { name: 'Edge', icon: 'uil-palette', description: 'Eye-catching vibrant', color: '#DC0070', bgColor: '#fff', textColor: '#1a1a1a', accentColor: '#00bcd4', buttonColor: '#DC0070', buttonTextColor: '#ffffff', borderRadius: '0', popupBorder: '10px solid #DC0070' },
]

// Track selected theme for popup styling
const selectedThemeStyle = ref(null)

// Keywords that trigger theme selection flow (browsing themes)
const themeKeywords = ['browse theme', 'show theme', 'explore theme', 'what themes']

// Keywords that trigger campaign improvement flow
const campaignImprovementKeywords = ['personalize', 'boost', 'submit rate', 'improve', 'optimize my campaign']

// Keywords that trigger seasonal/event flow (Black Friday, Christmas, etc.)
const seasonalKeywords = ['black friday', 'christmas', 'halloween', 'valentine', 'easter', 'new year', 'summer sale', 'cyber monday']

// Keywords that trigger usecase selection flow (existing behavior)
const usecaseKeywords = ['reduce', 'stop', 'convert', 'cart', 'abandon', 'email', 'list', 'signup', 'lead']

// Keywords that trigger boost submit rate flow (shows boost cards)
const boostSubmitRateKeywords = ['boost submit rate']

// Keywords that trigger popup creation flow
const createCampaignKeywords = ['create a popup', 'create new popup', 'new popup', 'create a new popup', 'create a campaign', 'create new campaign', 'new campaign', 'create a new campaign']

// Campaign theme options (first step in create campaign flow)
const campaignThemeOptions = ref([
  {
    id: 'build_list',
    name: 'Build my list',
    icon: 'uil-envelope-add',
    description: 'Grow your email and SMS subscriber base with high-converting signup forms, gamified popups, and lead magnets.',
    color: '#3B82F6'
  },
  {
    id: 'drive_sales',
    name: 'Drive sales',
    icon: 'uil-shopping-cart',
    description: 'Increase revenue with cart recovery, exit-intent offers, upsells, cross-sells, and personalized product recommendations.',
    color: '#10B981'
  },
  {
    id: 'guide_visitors',
    name: 'Guide visitors',
    icon: 'uil-compass',
    description: 'Help visitors find what they need with product finders, quizzes, surveys, and personalized navigation assistance.',
    color: '#8B5CF6'
  },
  {
    id: 'social_proof',
    name: 'Show social proof',
    icon: 'uil-users-alt',
    description: 'Build trust and urgency with recent purchase notifications, reviews, stock alerts, and real-time visitor counts.',
    color: '#F59E0B'
  }
])

const showCampaignThemes = ref(false)

// Campaign type options with educational descriptions (second step)
const campaignTypeOptions = ref([])

const showCampaignTypes = ref(false)

// Boost cards data (moved from HeroSection)
const boostCards = ref([
  {
    title: 'Black Friday 2026 - returning visitors',
    rate: '0.52%',
    average: '2.35%',
    label: 'conversion rate',
    image: 'black-friday',
    suggestedTactic: 'Personal welcome back'
  },
  {
    title: 'Product reco - Spain visitors',
    rate: '0.37%',
    average: '3.65%',
    label: 'conv. rate',
    image: 'product-reco',
    suggestedTactic: 'International Welcome'
  },
  {
    title: 'Lucky wheel - "tarsasjatekok" landing',
    rate: '0.23%',
    average: '5.13%',
    label: 'conv. rate',
    image: 'lucky-wheel',
    suggestedTactic: 'Tailored Referral Landing'
  },
])

const showBoostCards = ref(false)

// Determine flow type based on prompt
const determineFlowType = (prompt) => {
  const lowerPrompt = prompt.toLowerCase()

  // Check for create campaign keywords first
  for (const keyword of createCampaignKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'create_campaign'
    }
  }

  // Check for boost submit rate keywords first
  for (const keyword of boostSubmitRateKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'boost_submit_rate'
    }
  }

  // Check for seasonal/event keywords first (Black Friday, Christmas, etc.)
  for (const keyword of seasonalKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'seasonal'
    }
  }

  // Check for theme browsing keywords
  for (const keyword of themeKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'theme'
    }
  }

  // Check for campaign improvement keywords
  for (const keyword of campaignImprovementKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'campaign_improvement'
    }
  }

  // Check for usecase keywords
  for (const keyword of usecaseKeywords) {
    if (lowerPrompt.includes(keyword)) {
      return 'usecase'
    }
  }

  // Default to usecase if no clear match
  return 'usecase'
}

// User's campaigns with improvement suggestions
const userCampaigns = ref([
  {
    id: 1,
    name: 'Exit intent popup',
    type: 'Popup',
    subtype: 'A/B Test',
    impressions: '1,456',
    submits: '125',
    submitRate: '8.37%',
    submitRateNum: 8.37,
    status: 'needs_improvement',
    suggestions: [
      { tactic: 'Add countdown timer', description: 'Create urgency with a limited-time offer', impact: '+15-25% conversion', url: 'https://www.optimonk.com/exit-intent-popups/' },
      { tactic: 'Test gamification', description: 'Replace with Lucky Wheel for 13.23% avg conversion', impact: '+58% conversion', url: 'https://library.optimonk.com/templates/use-cases/gamification-popup-5fb534fb0e4fb2001328a154' }
    ]
  },
  {
    id: 2,
    name: 'Szerencsekerekek kampány',
    type: 'Popup',
    subtype: 'Lucky wheel',
    impressions: '2,341',
    submits: '287',
    submitRate: '12.26%',
    submitRateNum: 12.26,
    status: 'good',
    suggestions: [
      { tactic: 'Add personalization', description: 'Show different prizes based on cart value', impact: '+10-15% conversion', url: 'https://www.optimonk.com/personalization/' }
    ]
  },
  {
    id: 3,
    name: 'VIP embedded kampány',
    type: 'Embedded',
    subtype: null,
    impressions: '3,892',
    submits: '156',
    submitRate: '4.01%',
    submitRateNum: 4.01,
    status: 'critical',
    suggestions: [
      { tactic: 'Convert to popup', description: 'Popups have 3x higher visibility than embedded forms', impact: '+200% visibility', url: 'https://www.optimonk.com/popup-vs-embedded/' },
      { tactic: 'Add social proof', description: 'Show number of subscribers or recent signups', impact: '+12% conversion', url: 'https://www.optimonk.com/social-proof/' },
      { tactic: 'Simplify form fields', description: 'Reduce to email-only for 20% higher completion', impact: '+20% completion', url: 'https://www.optimonk.com/form-optimization/' }
    ]
  },
  {
    id: 4,
    name: 'Service Product Page Optimizer',
    type: 'Embedded',
    subtype: 'Product recommendation',
    impressions: '5,123',
    submits: '89',
    submitRate: '1.74%',
    submitRateNum: 1.74,
    status: 'critical',
    suggestions: [
      { tactic: 'Add exit-intent trigger', description: 'Catch leaving visitors with targeted offer', impact: '+17% recovery', url: 'https://www.optimonk.com/exit-intent-popups/' },
      { tactic: 'Personalize recommendations', description: 'Use browsing history for relevant products', impact: '+35% click-through', url: 'https://www.optimonk.com/product-recommendations/' },
      { tactic: 'Add urgency elements', description: 'Show stock levels or time-limited offers', impact: '+25% conversion', url: 'https://www.optimonk.com/urgency-tactics/' }
    ]
  },
  {
    id: 5,
    name: 'Black Friday 2026 - returning visitors',
    type: 'Popup',
    subtype: 'Seasonal',
    impressions: '8,456',
    submits: '44',
    submitRate: '0.52%',
    submitRateNum: 0.52,
    status: 'critical',
    suggestions: [
      { tactic: 'Increase offer value', description: 'Returning visitors expect exclusive deals', impact: '+40% conversion', url: 'https://www.optimonk.com/returning-visitors/' },
      { tactic: 'Add personalized greeting', description: 'Welcome back message increases engagement', impact: '+18% engagement', url: 'https://www.optimonk.com/personalization/' },
      { tactic: 'Use full-screen overlay', description: 'Higher visibility for seasonal campaigns', impact: '+30% visibility', url: 'https://library.optimonk.com/templates/themes/black-friday' }
    ]
  }
])

// OptiMonk Template Library - recommended templates by use case
const templateLibrary = {
  listBuilding: [
    { name: 'Email Popup', description: 'Classic email capture with 11% avg conversion', url: 'https://library.optimonk.com/templates/' },
    { name: 'Lucky Wheel', description: 'Gamified signup with 13.23% conversion rate', url: 'https://library.optimonk.com/templates/use-cases/gamification-popup-5fb534fb0e4fb2001328a154' },
    { name: 'Multi-step Popup', description: 'Qualify leads with progressive questions', url: 'https://library.optimonk.com/templates/' },
    { name: 'Conversational Popup', description: 'Chat-style engagement for higher completion', url: 'https://library.optimonk.com/templates/use-cases/conversational-popup-613b4920acdfbc001d24a57a' }
  ],
  cartAbandonment: [
    { name: 'Exit-Intent Discount', description: 'Save abandoners with limited-time offer', url: 'https://library.optimonk.com/templates/' },
    { name: 'Free Shipping Bar', description: 'Show threshold to unlock free shipping', url: 'https://library.optimonk.com/templates/' },
    { name: 'Cart Reminder Popup', description: 'Remind visitors of items in cart', url: 'https://library.optimonk.com/templates/' },
    { name: 'Countdown Timer', description: 'Create urgency with expiring offers', url: 'https://library.optimonk.com/templates/' }
  ],
  gamification: [
    { name: 'Lucky Wheel', description: 'Spin to win discounts - 13.23% conversion', url: 'https://library.optimonk.com/templates/use-cases/gamification-popup-5fb534fb0e4fb2001328a154' },
    { name: 'Scratch Card', description: 'Interactive reveal for discount codes', url: 'https://library.optimonk.com/templates/use-cases/use-lucky-wheels-to-offer-a-gamified-user-experience' },
    { name: 'Pick a Gift', description: 'Choose your reward experience', url: 'https://library.optimonk.com/templates/' }
  ],
  personalization: [
    { name: 'Product Recommendation', description: 'AI-powered product suggestions', url: 'https://library.optimonk.com/templates/' },
    { name: 'Returning Visitor Welcome', description: 'Personalized message for returning users', url: 'https://library.optimonk.com/templates/' },
    { name: 'Geo-targeted Popup', description: 'Location-based offers and content', url: 'https://library.optimonk.com/templates/' },
    { name: 'Browsing History Popup', description: 'Show recently viewed items', url: 'https://library.optimonk.com/templates/' }
  ]
}

// Track recommended templates
const recommendedTemplates = ref([])

// OptiMonk knowledge base - CRO best practices and statistics
const optimonkKnowledge = {
  stats: {
    avgConversionRate: '11.09%',
    top10PercentRate: '42.35%',
    desktopRate: '9.69%',
    mobileRate: '11.07%',
    cartAbandonmentRate: '17.12%',
    luckyWheelRate: '13.23%',
    feedbackRate: '12.62%',
    seasonalRate: '11.88%'
  },
  cartAbandonment: {
    mainCause: '48% of cart abandonment stems from unexpected costs',
    solutions: [
      'Display shipping costs early in the customer journey',
      'Use shipping bars to highlight free shipping thresholds',
      'Offer free shipping as a conversion incentive',
      'Eliminate mandatory account creation',
      'Streamline checkout process',
      'Provide multiple payment options'
    ]
  },
  personalization: {
    approaches: [
      'Targeted messaging based on visitor behavior',
      'Visitor segmentation using cart data and attributes',
      'Dynamic content delivery',
      'Product recommendations based on browsing history'
    ]
  },
  popupTypes: [
    'Exit-intent popups',
    'Lucky wheel / gamification',
    'Feedback surveys',
    'Seasonal promotions',
    'Sticky bars',
    'Full-screen overlays',
    'Embedded content'
  ]
}

// Get recommended templates based on topic
const getRecommendedTemplates = (prompt) => {
  const lowerPrompt = prompt.toLowerCase()
  if (lowerPrompt.includes('personalize') || lowerPrompt.includes('personal')) {
    return templateLibrary.personalization
  } else if (lowerPrompt.includes('submit') || lowerPrompt.includes('rate') || lowerPrompt.includes('boost') || lowerPrompt.includes('list') || lowerPrompt.includes('email')) {
    return templateLibrary.listBuilding
  } else if (lowerPrompt.includes('cart') || lowerPrompt.includes('abandon')) {
    return templateLibrary.cartAbandonment
  } else if (lowerPrompt.includes('gamif') || lowerPrompt.includes('wheel') || lowerPrompt.includes('game')) {
    return templateLibrary.gamification
  }
  return templateLibrary.listBuilding
}

// Mock CRO questions with suggestions based on topic with OptiMonk insights
const mockQuestions = {
  personalize: [
    {
      text: "Great choice! Personalization can significantly boost conversions. What visitor segments would you like to target?",
      suggestions: ["New visitors", "Returning customers", "Specific countries", "High cart value visitors"]
    },
    {
      text: "Based on OptiMonk data, the most effective personalization strategies vary by goal. Which approach interests you most?",
      suggestions: ["Product recommendations", "Dynamic content", "Targeted offers", "Behavioral triggers"]
    },
    {
      text: "What's your current conversion rate? The average popup conversion rate is 11.09%, but top performers achieve 42.35%!",
      suggestions: ["Below 5%", "5-10%", "10-15%", "Above 15%"]
    },
    {
      text: "I recommend creating a personalized campaign using visitor segmentation. Based on your answers, I suggest starting with dynamic content targeting. Shall I create a draft?",
      suggestions: ["Yes, create a draft", "Show me examples first", "I need more options"]
    }
  ],
  submit: [
    {
      text: "I'd love to help boost your submit rate! According to OptiMonk data, the average popup conversion rate is 11.09%, with top 10% performers hitting 42.35%. What's your current rate?",
      suggestions: ["Below 5%", "5-10%", "10-15%", "I don't know"]
    },
    {
      text: "What type of form are you optimizing? Lucky wheel popups achieve 13.23% conversion rates, while feedback forms hit 12.62%.",
      suggestions: ["Newsletter signup", "Lead generation", "Lucky wheel", "Feedback survey"]
    },
    {
      text: "Have you tried gamification? Lucky wheels are one of the highest-converting popup types. What incentives work best for your audience?",
      suggestions: ["Discount codes", "Free shipping", "Free content/ebook", "Contest entry"]
    },
    {
      text: "Based on your goals, I recommend A/B testing different popup formats. Which would you like to try first?",
      suggestions: ["Lucky wheel campaign", "Traditional signup form", "Exit-intent popup", "Compare all options"]
    }
  ],
  cart: [
    {
      text: "Cart abandonment popups have the highest conversion rate at 17.12%! Did you know that 48% of cart abandonment is caused by unexpected costs? At what stage do most of your visitors leave?",
      suggestions: ["At checkout", "When seeing shipping costs", "During payment", "I'm not sure"]
    },
    {
      text: "Key strategies to reduce abandonment: display shipping costs early, offer free shipping thresholds, and simplify checkout. Do you currently show any exit-intent popups?",
      suggestions: ["Yes, but it's not working well", "No, I haven't tried", "Yes, it works great", "I use other methods"]
    },
    {
      text: "What's your average cart value? This helps determine the best incentive strategy.",
      suggestions: ["Under $50", "$50-100", "$100-200", "Over $200"]
    },
    {
      text: "I recommend an exit-intent popup with a limited-time shipping offer. This approach targets the #1 cause of abandonment. What type of offer would you prefer?",
      suggestions: ["Free shipping", "10% discount", "Free gift", "Countdown timer only"]
    }
  ],
  default: [
    {
      text: "I can help optimize your conversions! OptiMonk users see average popup conversion rates of 11.09%. What's your primary goal?",
      suggestions: ["Build email list", "Increase sales", "Reduce cart abandonment", "Boost engagement"]
    },
    {
      text: "What's the main action you want visitors to take?",
      suggestions: ["Sign up for newsletter", "Complete purchase", "Request a demo", "Download content"]
    },
    {
      text: "Are you targeting desktop or mobile users? Interestingly, mobile converts slightly higher at 11.07% vs desktop at 9.69%.",
      suggestions: ["Desktop only", "Mobile only", "Both equally", "Mobile-first"]
    },
    {
      text: "Based on your needs, I can create a customized campaign. Which format appeals to you?",
      suggestions: ["Popup", "Sticky bar", "Full-screen overlay", "Embedded content"]
    }
  ]
}

const currentSuggestions = ref([])

const getQuestionSet = (prompt) => {
  const lowerPrompt = prompt.toLowerCase()
  if (lowerPrompt.includes('personalize') || lowerPrompt.includes('personal')) {
    return mockQuestions.personalize
  } else if (lowerPrompt.includes('submit') || lowerPrompt.includes('rate') || lowerPrompt.includes('boost')) {
    return mockQuestions.submit
  } else if (lowerPrompt.includes('cart') || lowerPrompt.includes('abandon')) {
    return mockQuestions.cart
  }
  return mockQuestions.default
}

const scrollToBottom = async () => {
  await nextTick()
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
}

const addAgentMessage = async (content, suggestions = []) => {
  isTyping.value = true
  await new Promise(resolve => setTimeout(resolve, 1000 + Math.random() * 1000))
  isTyping.value = false

  messages.value.push({
    id: Date.now(),
    type: 'agent',
    content,
    timestamp: new Date()
  })

  currentSuggestions.value = suggestions
  scrollToBottom()
}

const selectSuggestion = async (suggestion) => {
  currentSuggestions.value = []

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: suggestion,
    timestamp: new Date()
  })
  scrollToBottom()

  // Get next question
  const questions = getQuestionSet(props.initialPrompt)
  if (questionIndex.value < questions.length) {
    const nextQ = questions[questionIndex.value]
    await addAgentMessage(nextQ.text, nextQ.suggestions)
    questionIndex.value++
  }
}

const sendMessage = async () => {
  if (!userInput.value.trim()) return

  currentSuggestions.value = []

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: userInput.value,
    timestamp: new Date()
  })

  userInput.value = ''
  scrollToBottom()

  // Get next question
  const questions = getQuestionSet(props.initialPrompt)
  if (questionIndex.value < questions.length) {
    const nextQ = questions[questionIndex.value]
    await addAgentMessage(nextQ.text, nextQ.suggestions)
    questionIndex.value++
  }
}

const handleClose = () => {
  emit('close')
}

// Select a use case template - now shows themes instead of starting campaign creation
const selectTemplate = async (template) => {
  recommendedTemplates.value = []
  selectedTemplate.value = template

  // Show preview with default style, but don't start campaign creation yet
  showPreview.value = true
  campaignCreationStarted.value = true
  currentStep.value = 1

  // Reset theme style to default
  selectedThemeStyle.value = null

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: `I want to use: ${template.name}`,
    timestamp: new Date()
  })
  scrollToBottom()

  await addAgentMessage(`Great choice! "${template.name}" is one of our most effective tactics. Now let's choose a visual theme for your popup. Select a theme below to see how it looks:`)

  // Show themes for selection
  showThemes.value = true
}

// Track selected campaign for improvement
const selectedCampaign = ref(null)

// Select a campaign to improve
const selectCampaignToImprove = async (campaign) => {
  showCampaignList.value = false
  selectedCampaign.value = campaign

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: `I want to improve: ${campaign.name}`,
    timestamp: new Date()
  })
  scrollToBottom()

  const statusText = campaign.status === 'critical' ? 'needs significant improvement' :
                     campaign.status === 'needs_improvement' ? 'has room for optimization' : 'is performing well'

  await addAgentMessage(`Great choice! "${campaign.name}" currently has a ${campaign.submitRate} submit rate and ${statusText}. Here are my recommendations based on OptiMonk best practices:`)
}

// Apply a suggestion to a campaign
const applySuggestion = async (suggestion) => {
  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: `Apply: ${suggestion.tactic}`,
    timestamp: new Date()
  })
  scrollToBottom()

  await addAgentMessage(`Excellent! I'll help you implement "${suggestion.tactic}". ${suggestion.description}. This typically results in ${suggestion.impact}. Let me set this up for you...`)

  // Start campaign creation flow
  selectedTemplate.value = {
    name: suggestion.tactic,
    description: suggestion.description
  }
  showPreview.value = true
  campaignCreationStarted.value = true
  currentStep.value = 1
  selectedCampaign.value = null
}

// Select a boost card to improve
const selectBoostCard = async (card) => {
  showBoostCards.value = false

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: `I want to improve: ${card.title}`,
    timestamp: new Date()
  })
  scrollToBottom()

  await addAgentMessage(`Great choice! The "${card.title}" segment currently has a ${card.rate} ${card.label}, which is significantly below the ${card.average} average. Here are my recommendations to boost this:`)

  // Show relevant recommendations
  recommendedTemplates.value = [
    { name: 'Personalized Exit-Intent Popup', description: 'Catch leaving visitors with a tailored offer for this segment', url: 'https://library.optimonk.com/templates/' },
    { name: 'Lucky Wheel Gamification', description: 'Engage visitors with an interactive spin-to-win experience - 13.23% avg conversion', url: 'https://library.optimonk.com/templates/use-cases/gamification-popup-5fb534fb0e4fb2001328a154' },
    { name: 'Countdown Timer Popup', description: 'Create urgency with a limited-time offer for this segment', url: 'https://library.optimonk.com/templates/' },
    { name: 'Multi-step Survey', description: 'Qualify visitors with questions before showing the offer', url: 'https://library.optimonk.com/templates/' }
  ]
}

// Track popup customization options
const showCustomizationOptions = ref(false)
const customizationOptions = [
  { id: 'change_button_text', label: "Change 'Get my discount' to 'Claim my offer'", icon: 'uil-text' },
  { id: 'bold_title', label: "Make the title text bold", icon: 'uil-bold' },
  { id: 'center_content', label: "Center the coupon code", icon: 'uil-align-center' },
  { id: 'change_button_color', label: "Change the button color to blue", icon: 'uil-palette' }
]

// Track applied customizations
const appliedCustomizations = ref([])

// Select a theme - immediately updates popup preview style (no message, just visual update)
const selectTheme = async (theme) => {
  // Update the popup preview style immediately
  selectedThemeStyle.value = {
    bgColor: theme.bgColor,
    textColor: theme.textColor,
    accentColor: theme.accentColor,
    buttonColor: theme.buttonColor,
    buttonTextColor: theme.buttonTextColor,
    buttonBorderColor: theme.buttonBorderColor,
    borderRadius: theme.borderRadius,
    fontFamily: theme.fontFamily,
    fontWeight: theme.fontWeight,
    popupBorder: theme.popupBorder,
    icon: theme.icon,
    name: theme.name
  }

  // If we already have a selected template, update its styling
  if (selectedTemplate.value) {
    selectedTemplate.value = {
      ...selectedTemplate.value,
      themeName: theme.name
    }
  }

  // In create_campaign flow, just update preview - no message needed
  // User can keep clicking different themes to preview them
}

// Apply a customization option
const applyCustomization = async (option) => {
  // Add to applied customizations
  if (!appliedCustomizations.value.includes(option.id)) {
    appliedCustomizations.value.push(option.id)
  }

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: option.label,
    timestamp: new Date()
  })
  scrollToBottom()

  // Update popup preview based on customization
  if (option.id === 'change_button_color') {
    selectedThemeStyle.value = {
      ...selectedThemeStyle.value,
      buttonColor: '#2196f3',
      buttonTextColor: '#ffffff'
    }
  }

  // Hide customization options after selection
  showCustomizationOptions.value = false

  await addAgentMessage(`Done! I've applied the change. The popup preview has been updated. What else can I help you with?`)
}

// Skip customization and continue
const skipCustomization = async () => {
  showCustomizationOptions.value = false
  currentStep.value = 2

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: "No, continue to targeting",
    timestamp: new Date()
  })
  scrollToBottom()

  await addAgentMessage(`Perfect! Let's move on to targeting. Who should see this popup?`)
}

// Select a campaign theme (first step)
const selectCampaignTheme = async (theme) => {
  showCampaignThemes.value = false

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: theme.name,
    timestamp: new Date()
  })
  scrollToBottom()

  // Set campaign type options based on selected theme
  if (theme.id === 'build_list') {
    campaignTypeOptions.value = [
      { id: 'email_popup', name: 'Email Popup', icon: 'uil-envelope', description: 'Classic email signup form - simple and effective. Average 11.09% conversion rate.', stats: '11.09% avg', bestFor: 'Quick list building' },
      { id: 'lucky_wheel', name: 'Lucky Wheel', icon: 'uil-dice-five', description: 'Gamified signup experience - visitors spin to win discounts. Highest conversion rate at 13.23%.', stats: '13.23% avg', bestFor: 'Engagement + signups' },
      { id: 'multi_step', name: 'Multi-step Popup', icon: 'uil-layer-group', description: 'Qualify leads with questions before asking for email. Better lead quality.', stats: '9.8% avg', bestFor: 'Lead qualification' },
      { id: 'conversational', name: 'Conversational Popup', icon: 'uil-comment-alt-dots', description: 'Chat-style engagement that feels personal. Great for building rapport.', stats: '10.5% avg', bestFor: 'Personal connection' }
    ]
    await addAgentMessage(`Great choice! Building your email list is the foundation of retention marketing. Here are the most effective formats - Lucky Wheel has the highest conversion rate, but each has its strengths:`)
  } else if (theme.id === 'drive_sales') {
    campaignTypeOptions.value = [
      { id: 'exit_intent', name: 'Exit-Intent Offer', icon: 'uil-exit', description: 'Catch leaving visitors with a compelling last-chance offer. Recovers 10-15% of lost sales.', stats: '17.12% avg', bestFor: 'Cart recovery' },
      { id: 'countdown', name: 'Countdown Timer', icon: 'uil-clock', description: 'Create urgency with a ticking clock. Time-limited offers convert 25-40% better.', stats: '+35% urgency', bestFor: 'Flash sales' },
      { id: 'free_shipping', name: 'Free Shipping Bar', icon: 'uil-truck', description: 'Show progress toward free shipping threshold. Increases average order value.', stats: '+15% AOV', bestFor: 'Increasing cart value' },
      { id: 'product_reco', name: 'Product Recommendations', icon: 'uil-box', description: 'AI-powered suggestions based on browsing. Boosts AOV by 10-30%.', stats: '+20% AOV', bestFor: 'Upsell/cross-sell' }
    ]
    await addAgentMessage(`Smart choice! Driving sales is where popups really shine. Exit-intent offers have the highest conversion rate, but countdown timers create the most urgency:`)
  } else if (theme.id === 'guide_visitors') {
    campaignTypeOptions.value = [
      { id: 'product_finder', name: 'Product Finder Quiz', icon: 'uil-search', description: 'Help visitors find the right product with guided questions. Great for complex catalogs.', stats: '8.5% completion', bestFor: 'Large catalogs' },
      { id: 'survey', name: 'Preference Survey', icon: 'uil-clipboard-notes', description: 'Learn what visitors want to personalize their experience. Valuable insights.', stats: '12.62% completion', bestFor: 'Personalization' },
      { id: 'welcome_mat', name: 'Welcome Message', icon: 'uil-smile', description: 'Greet visitors and guide them based on their needs. Sets the right tone.', stats: '15% engagement', bestFor: 'First impressions' },
      { id: 'exit_survey', name: 'Exit Survey', icon: 'uil-comment-question', description: 'Understand why visitors leave without buying. Invaluable feedback.', stats: '6.5% completion', bestFor: 'Learning & improving' }
    ]
    await addAgentMessage(`Helping visitors navigate is key to conversion! Here are the best tools to guide them to what they need:`)
  } else if (theme.id === 'social_proof') {
    campaignTypeOptions.value = [
      { id: 'recent_purchase', name: 'Recent Purchase Notification', icon: 'uil-shopping-bag', description: 'Show real-time purchases to create FOMO and trust. Subtle but effective.', stats: '+12% conversion', bestFor: 'Building trust' },
      { id: 'stock_alert', name: 'Low Stock Alert', icon: 'uil-exclamation-triangle', description: 'Show limited availability to create urgency. Drives immediate action.', stats: '+18% urgency', bestFor: 'Scarcity' },
      { id: 'visitor_count', name: 'Live Visitor Count', icon: 'uil-users-alt', description: 'Display how many people are viewing a product. Builds credibility.', stats: '+8% trust', bestFor: 'Popular products' },
      { id: 'reviews_popup', name: 'Review Highlight', icon: 'uil-star', description: 'Showcase top reviews at the right moment. Social proof that converts.', stats: '+15% conversion', bestFor: 'Hesitant buyers' }
    ]
    await addAgentMessage(`Social proof is powerful! Nothing convinces like seeing others buy. Here are the best ways to show it:`)
  }

  showCampaignTypes.value = true
}

// Select a campaign type (second step)
const selectCampaignType = async (campaignType) => {
  showCampaignTypes.value = false

  messages.value.push({
    id: Date.now(),
    type: 'user',
    content: campaignType.name,
    timestamp: new Date()
  })
  scrollToBottom()

  // Set up the template based on campaign type
  selectedTemplate.value = {
    name: campaignType.name,
    description: campaignType.description
  }

  // Show themes for styling
  showThemes.value = true
  await addAgentMessage(`Excellent choice! Now let's pick a visual style for your "${campaignType.name}" campaign. Choose a theme that matches your brand:`)
}

// Generate personalized response based on the user's prompt
const getPersonalizedResponse = (prompt) => {
  const lowerPrompt = prompt.toLowerCase()

  // Black Friday specific
  if (lowerPrompt.includes('black friday')) {
    return "I'd love to help you create high-converting Black Friday campaigns! 🛒 Black Friday is one of the biggest sales events, and with the right popups, you can capture a lot more revenue. Here are the best Black Friday tactics I recommend:"
  }

  // Personalization specific
  if (lowerPrompt.includes('personalize') || lowerPrompt.includes('personalization') || lowerPrompt.includes('segment')) {
    return "Great idea! Personalization is key to boosting conversions. By showing relevant content to different visitor segments, you can increase engagement by up to 40%. I've analyzed your campaigns - here are the ones that could benefit most from personalization:"
  }

  // Cart abandonment specific
  if (lowerPrompt.includes('cart') || lowerPrompt.includes('abandon')) {
    return "Smart move! Cart abandonment is a huge opportunity - the average rate is 70%, but with exit-intent popups you can recover 10-15% of those lost sales. Here are proven tactics to stop cart abandonment:"
  }

  // Submit rate / conversion boost
  if (lowerPrompt.includes('submit') || lowerPrompt.includes('boost') || lowerPrompt.includes('conversion')) {
    return "Let's boost those conversion rates! The average popup conversion is 11.09%, but top performers hit 42%+. I've identified which of your campaigns have the most room for improvement:"
  }

  // Theme/design related
  if (lowerPrompt.includes('theme') || lowerPrompt.includes('design') || lowerPrompt.includes('style')) {
    return "I'll help you find the perfect design! We have themes for every occasion - from seasonal campaigns to minimalist styles. Here are our most popular themes:"
  }

  // Email list building
  if (lowerPrompt.includes('email') || lowerPrompt.includes('list') || lowerPrompt.includes('signup') || lowerPrompt.includes('subscriber')) {
    return "Building your email list is a great strategy! With the right popup, you can grow your list 10x faster. Here are the most effective list-building tactics:"
  }

  // Default fallback
  return "I'm here to help you optimize your campaigns! Based on your request, here are some recommendations:"
}

// Initialize chat when component becomes visible
watch(() => props.visible, async (newVal) => {
  if (newVal && props.initialPrompt && messages.value.length === 0) {
    // Determine which flow to use
    flowType.value = determineFlowType(props.initialPrompt)

    // Add user's initial prompt
    messages.value.push({
      id: Date.now(),
      type: 'user',
      content: props.initialPrompt,
      timestamp: new Date()
    })

    // Get personalized response based on prompt
    const personalizedResponse = getPersonalizedResponse(props.initialPrompt)

    if (flowType.value === 'create_campaign') {
      // Create popup flow - show preview immediately and ask to choose a style
      showPreview.value = true
      campaignCreationStarted.value = true
      currentStep.value = 1

      // Set a default template for preview with Starter theme
      selectedTemplate.value = {
        name: 'New Popup',
        description: 'Your new popup'
      }

      // Apply default Branded theme
      selectedThemeStyle.value = {
        bgColor: '#ffffff',
        textColor: '#DC0070',
        accentColor: '#DC0070',
        buttonColor: '#DC0070',
        buttonTextColor: '#ffffff',
        icon: 'uil-layer-group',
        name: 'Branded'
      }

      // Show visual themes as first step
      showThemes.value = true
      await addAgentMessage("Great! Let's create a new popup. First, choose a visual style. Click on any theme to see it applied to your popup:")
    } else if (flowType.value === 'boost_submit_rate') {
      // Boost submit rate flow - show boost cards
      showBoostCards.value = true
      await addAgentMessage("I've analyzed your campaigns and found some segments with below-average submit rates. Here are the ones that need the most attention:")
    } else if (flowType.value === 'theme') {
      // Theme selection flow
      showThemes.value = true
      await addAgentMessage(personalizedResponse)
    } else if (flowType.value === 'seasonal') {
      // Seasonal campaign flow (Black Friday, Christmas, etc.)
      // Immediately switch to right-side chat view with preview
      const lowerPrompt = props.initialPrompt.toLowerCase()

      // Set up campaign creation mode immediately
      showPreview.value = true
      campaignCreationStarted.value = true
      currentStep.value = 1

      if (lowerPrompt.includes('black friday') || lowerPrompt.includes('cyber monday')) {
        selectedTemplate.value = {
          name: 'Black Friday Campaign',
          description: 'High-converting Black Friday popup campaign'
        }
        recommendedTemplates.value = [
          { name: 'Black Friday Countdown', description: 'Create urgency with a countdown to your biggest sale', url: 'https://library.optimonk.com/templates/themes/black-friday' },
          { name: 'VIP Early Access', description: 'Reward loyal customers with exclusive early deals', url: 'https://library.optimonk.com/templates/' },
          { name: 'Exit-Intent Discount', description: 'Save abandoners with a limited-time Black Friday offer', url: 'https://library.optimonk.com/templates/' },
          { name: 'Free Shipping Bar', description: 'Highlight free shipping threshold during the sale', url: 'https://library.optimonk.com/templates/' }
        ]
      } else if (lowerPrompt.includes('christmas') || lowerPrompt.includes('holiday')) {
        selectedTemplate.value = {
          name: 'Christmas Campaign',
          description: 'Festive holiday popup campaign'
        }
        recommendedTemplates.value = [
          { name: 'Holiday Gift Guide', description: 'Help shoppers find the perfect gift', url: 'https://library.optimonk.com/templates/themes/christmas' },
          { name: 'Christmas Countdown', description: 'Create festive urgency with a holiday countdown', url: 'https://library.optimonk.com/templates/' },
          { name: 'Gift Wrapping Offer', description: 'Offer free gift wrapping to boost conversions', url: 'https://library.optimonk.com/templates/' }
        ]
      } else {
        selectedTemplate.value = {
          name: 'Seasonal Campaign',
          description: 'Seasonal promotion campaign'
        }
        recommendedTemplates.value = templateLibrary.cartAbandonment
      }
      await addAgentMessage(personalizedResponse)
    } else if (flowType.value === 'campaign_improvement') {
      // Campaign improvement flow
      showCampaignList.value = true
      await addAgentMessage(personalizedResponse)
    } else {
      // Usecase selection flow (existing behavior)
      recommendedTemplates.value = getRecommendedTemplates(props.initialPrompt)
      await addAgentMessage(personalizedResponse)
    }

    questionIndex.value = 0
  }
}, { immediate: true })
</script>

<template>
  <div v-if="visible" class="flex flex-col h-screen max-h-screen overflow-hidden pt-2 pb-2">
    <!-- Campaign Creation Header - shows after template selection -->
    <div v-if="campaignCreationStarted" class="flex items-center justify-between px-4 py-2 bg-white border-b border-gray-100 mb-3 shrink-0">
      <!-- Steps -->
      <div class="flex items-center gap-1">
        <template v-for="(step, index) in campaignSteps" :key="step.id">
          <div class="flex items-center">
            <div
              :class="[
                'flex items-center gap-2 px-3 py-1 rounded-full text-[12px] font-medium transition-colors',
                currentStep === step.id
                  ? 'bg-orange-50 text-orange-600'
                  : currentStep > step.id
                    ? 'text-green-600'
                    : 'text-gray-400'
              ]"
            >
              <span
                :class="[
                  'w-5 h-5 rounded-full flex items-center justify-center text-[10px] font-semibold',
                  currentStep === step.id
                    ? 'bg-orange-500 text-white'
                    : currentStep > step.id
                      ? 'bg-green-500 text-white'
                      : 'bg-gray-200 text-gray-500'
                ]"
              >
                <i v-if="currentStep > step.id" class="uil uil-check text-[11px]"></i>
                <span v-else>{{ step.id }}</span>
              </span>
              {{ step.name }}
            </div>
            <i v-if="index < campaignSteps.length - 1" class="uil uil-angle-right text-gray-300 mx-1"></i>
          </div>
        </template>
      </div>

      <!-- Device Selector & Publish -->
      <div class="flex items-center gap-4">
        <!-- Device Selector -->
        <div class="flex items-center bg-gray-100 rounded-lg p-1">
          <button
            @click="selectedDevice = 'desktop'"
            :class="[
              'flex items-center justify-center w-8 h-8 rounded-md transition-colors',
              selectedDevice === 'desktop' ? 'bg-white shadow-sm text-gray-700' : 'text-gray-400 hover:text-gray-600'
            ]"
          >
            <i class="uil uil-desktop text-[16px]"></i>
          </button>
          <button
            @click="selectedDevice = 'mobile'"
            :class="[
              'flex items-center justify-center w-8 h-8 rounded-md transition-colors',
              selectedDevice === 'mobile' ? 'bg-white shadow-sm text-gray-700' : 'text-gray-400 hover:text-gray-600'
            ]"
          >
            <i class="uil uil-mobile-android text-[16px]"></i>
          </button>
        </div>

        <!-- Publish Button (disabled) -->
        <button
          disabled
          class="px-4 py-2 rounded-lg text-[13px] font-medium bg-gray-100 text-gray-400 cursor-not-allowed"
        >
          Publish
        </button>
      </div>
    </div>

    <!-- Main Content Area -->
    <div class="flex flex-1 gap-4 min-h-0 overflow-hidden pb-2" :class="campaignCreationStarted ? 'justify-start' : 'justify-center'">
      <!-- Left Panel - Website Preview (only shows after template selection) -->
      <div v-if="campaignCreationStarted" class="flex-1 flex flex-col bg-white border border-gray-100 overflow-hidden min-h-0" style="border-radius: 8px;">

        <!-- Preview Content - Dummy Website -->
        <div class="flex-1 overflow-hidden bg-white p-4 relative">
          <!-- Dummy E-commerce Website -->
          <div class="space-y-6">
            <!-- Dummy Header -->
            <div class="flex items-center justify-between pb-4 border-b border-gray-100">
              <div class="flex items-center gap-6">
                <div class="w-24 h-8 bg-gray-200 rounded"></div>
                <div class="flex gap-4">
                  <div class="w-16 h-4 bg-gray-100 rounded"></div>
                  <div class="w-16 h-4 bg-gray-100 rounded"></div>
                  <div class="w-16 h-4 bg-gray-100 rounded"></div>
                </div>
              </div>
              <div class="flex items-center gap-3">
                <div class="w-8 h-8 bg-gray-100 rounded-full"></div>
                <div class="w-8 h-8 bg-gray-100 rounded-full"></div>
              </div>
            </div>

            <!-- Dummy Hero Banner -->
            <div class="bg-gradient-to-r from-gray-100 to-gray-50 rounded-xl p-8 text-center">
              <div class="w-48 h-6 bg-gray-200 rounded mx-auto mb-3"></div>
              <div class="w-64 h-4 bg-gray-100 rounded mx-auto mb-4"></div>
              <div class="w-28 h-10 bg-gray-300 rounded-lg mx-auto"></div>
            </div>

            <!-- Dummy Products Grid -->
            <div>
              <div class="w-32 h-5 bg-gray-200 rounded mb-4"></div>
              <div class="grid grid-cols-3 gap-4">
                <div v-for="i in 6" :key="i" class="border border-gray-100 rounded-lg p-3">
                  <div class="aspect-square bg-gray-100 rounded-lg mb-3"></div>
                  <div class="w-full h-4 bg-gray-100 rounded mb-2"></div>
                  <div class="w-16 h-4 bg-gray-200 rounded"></div>
                </div>
              </div>
            </div>

            <!-- Popup Preview Overlay - dynamic theme styling with image on right -->
            <div v-if="selectedTemplate" class="absolute inset-0 bg-black/20 flex items-center justify-center" style="border-radius: 0 0 8px 8px;">
              <div
                class="shadow-2xl overflow-hidden flex transition-all duration-300 relative"
                :style="{
                  backgroundColor: selectedThemeStyle?.bgColor || '#ffffff',
                  width: '680px',
                  minHeight: '400px',
                  borderRadius: selectedThemeStyle?.borderRadius !== undefined ? selectedThemeStyle.borderRadius : '16px',
                  border: selectedThemeStyle?.popupBorder || 'none'
                }"
              >
                <!-- Close button -->
                <button
                  class="absolute top-3 right-3 w-8 h-8 flex items-center justify-center transition-all duration-200 z-10"
                  :style="{
                    backgroundColor: selectedThemeStyle?.bgColor === '#1a1a1a' || selectedThemeStyle?.bgColor === '#1a1a2e' ? 'rgba(255,255,255,0.1)' : 'rgba(0,0,0,0.05)',
                    color: selectedThemeStyle?.textColor || '#6b7280',
                    borderRadius: selectedThemeStyle?.borderRadius !== undefined ? selectedThemeStyle.borderRadius : '50%'
                  }"
                >
                  <i class="uil uil-times text-lg"></i>
                </button>
                <!-- Left side - Content -->
                <div class="w-1/2 p-8 flex flex-col justify-center">
                  <div class="text-left">
                    <!-- Domain logo text -->
                    <div
                      class="text-lg font-bold mb-4 transition-all duration-300"
                      :style="{ color: selectedThemeStyle?.bgColor === '#1a1a1a' || selectedThemeStyle?.bgColor === '#1a1a2e' || selectedThemeStyle?.bgColor === '#c41e3a' || selectedThemeStyle?.bgColor === '#DC0070' ? '#ffffff' : '#1a1a1a' }"
                    >
                      {{ (selectedDomain?.name || 'telekom').replace(/\.(hu|com|eu|org|net|io|co|de|at|sk|ro)$/i, '') }}
                    </div>
                    <h4
                      class="text-2xl mb-3 transition-all duration-300"
                      :class="appliedCustomizations.includes('bold_title') ? 'font-bold' : 'font-semibold'"
                      :style="{ color: selectedThemeStyle?.textColor || '#1f2937', fontFamily: selectedThemeStyle?.fontFamily || 'inherit', fontSize: selectedThemeStyle?.fontFamily ? '32px' : '24px', fontWeight: selectedThemeStyle?.fontWeight || '600' }"
                    >
                      {{ selectedThemeStyle?.name ? selectedThemeStyle.name + ' Sale!' : selectedTemplate.name }}
                    </h4>
                    <p
                      class="text-[14px] mb-5 transition-all duration-300"
                      :style="{ color: selectedThemeStyle?.textColor ? (selectedThemeStyle.textColor + 'cc') : '#6b7280' }"
                    >
                      Get exclusive discounts on your favorite products
                    </p>
                    <div class="space-y-3">
                      <input
                        type="email"
                        placeholder="Enter your email"
                        class="w-full px-4 py-3 border text-[14px] transition-all duration-300"
                        :style="{
                          borderColor: '#e5e7eb',
                          backgroundColor: selectedThemeStyle?.bgColor === '#1a1a1a' || selectedThemeStyle?.bgColor === '#1a1a2e' ? '#2a2a3e' : '#ffffff',
                          color: selectedThemeStyle?.textColor || '#374151',
                          borderRadius: selectedThemeStyle?.borderRadius !== undefined ? selectedThemeStyle.borderRadius : '8px'
                        }"
                      />
                      <button
                        class="w-full py-3 text-[14px] font-medium transition-all duration-300"
                        :style="{
                          backgroundColor: appliedCustomizations.includes('change_button_color') ? '#2196f3' : (selectedThemeStyle?.buttonColor || '#ED5A29'),
                          color: appliedCustomizations.includes('change_button_color') ? '#ffffff' : (selectedThemeStyle?.buttonTextColor || '#ffffff'),
                          borderRadius: selectedThemeStyle?.borderRadius !== undefined ? selectedThemeStyle.borderRadius : '8px',
                          border: selectedThemeStyle?.buttonBorderColor ? '2px solid ' + selectedThemeStyle.buttonBorderColor : 'none'
                        }"
                      >
                        {{ appliedCustomizations.includes('change_button_text') ? 'Claim my offer' : 'Get my discount' }}
                      </button>
                    </div>
                  </div>
                </div>
                <!-- Right side - Product image -->
                <div
                  class="w-1/2 overflow-hidden"
                  :style="{ padding: selectedThemeStyle?.name === 'Pure' ? '20px' : '0' }"
                >
                  <img
                    src="https://images.unsplash.com/photo-1596461404969-9ae70f2830c1?w=600&q=80"
                    alt="Product"
                    class="w-full h-full object-cover"
                    :style="{ borderRadius: selectedThemeStyle?.name === 'Pure' ? '12px' : '0' }"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

    <!-- Chat Panel -->
    <div :class="[
      'flex flex-col bg-white overflow-hidden min-h-0',
      campaignCreationStarted ? 'w-[360px] shrink-0' : 'w-[500px] max-w-full'
    ]">
      <!-- Messages -->
      <div ref="chatContainer" class="flex-1 overflow-y-auto py-5 space-y-4 bg-white pl-0 pr-2">
        <div
          v-for="(message, index) in messages"
          :key="message.id"
          :class="[
            'flex mb-3',
            message.type === 'user' ? 'justify-end' : 'justify-start'
          ]"
        >
          <div
            :class="[
              'max-w-[90%] px-4 py-2.5 rounded-2xl text-[13px] leading-relaxed',
              message.type === 'user'
                ? 'bg-gray-100 text-gray-800 rounded-br-md'
                : 'text-gray-700 rounded-bl-md'
            ]"
            :style="message.type === 'agent' ? 'background-color: #FFF7F2;' : ''"
          >
            {{ message.content }}
          </div>
        </div>

        <!-- Boost cards - show when flowType is 'boost_submit_rate' -->
        <div v-if="showBoostCards && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="space-y-2">
            <div
              v-for="card in boostCards"
              :key="card.title"
              @click="selectBoostCard(card)"
              class="border-2 border-gray-100 hover:shadow-sm transition-all cursor-pointer"
              style="background-color: #FAFAFA; padding: 8px; border-radius: 8px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-center gap-3">
                <!-- Campaign image -->
                <div class="w-32 h-20 shrink-0 bg-gray-200" style="border-radius: 8px;"></div>
                <div class="flex-1 min-w-0">
                  <!-- Tactic name -->
                  <p class="text-[12px] font-medium mb-1 text-gray-800">
                    {{ card.suggestedTactic }}
                  </p>
                  <h4 class="font-medium text-gray-500 text-[13px] mb-1 truncate">{{ card.title }}</h4>
                  <p class="text-[11px] text-gray-500 leading-relaxed">
                    In the last 30 days, this segment had a
                    <span class="font-medium" style="color: #E4252D;">{{ card.rate }}</span>
                    {{ card.label }} compared to a
                    <span class="font-medium text-gray-700">{{ card.average }}</span>
                    average.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Campaign theme selection (first step) - show when flowType is 'create_campaign' -->
        <div v-if="showCampaignThemes && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="grid grid-cols-2 gap-2">
            <div
              v-for="theme in campaignThemeOptions"
              :key="theme.id"
              @click="selectCampaignTheme(theme)"
              class="border-2 border-gray-100 hover:shadow-sm transition-all cursor-pointer"
              style="background-color: #FAFAFA; padding: 16px; border-radius: 12px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="text-center">
                <!-- Icon -->
                <div
                  class="w-12 h-12 mx-auto mb-3 flex items-center justify-center"
                  :style="{ backgroundColor: theme.color + '15', borderRadius: '12px' }"
                >
                  <i :class="['uil', theme.icon]" :style="{ fontSize: '24px', color: theme.color }"></i>
                </div>
                <h4 class="font-semibold text-gray-800 text-[13px] mb-2">{{ theme.name }}</h4>
                <p class="text-[11px] text-gray-500 leading-relaxed">{{ theme.description }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Campaign type selection (second step) -->
        <div v-if="showCampaignTypes && campaignTypeOptions.length > 0 && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="space-y-2">
            <div
              v-for="campaignType in campaignTypeOptions"
              :key="campaignType.id"
              @click="selectCampaignType(campaignType)"
              class="border-2 border-gray-100 hover:shadow-sm transition-all cursor-pointer"
              style="background-color: #FAFAFA; padding: 12px; border-radius: 8px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-start gap-3">
                <!-- Icon -->
                <div class="w-10 h-10 shrink-0 bg-orange-50 flex items-center justify-center" style="border-radius: 8px;">
                  <i :class="['uil', campaignType.icon]" style="font-size: 20px; color: #ED5A29;"></i>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center gap-2 mb-1">
                    <h4 class="font-semibold text-gray-800 text-[13px]">{{ campaignType.name }}</h4>
                    <span class="px-2 py-0.5 rounded-full text-[10px] font-medium bg-green-100 text-green-600">
                      {{ campaignType.stats }}
                    </span>
                  </div>
                  <p class="text-[12px] text-gray-600 leading-relaxed mb-2">{{ campaignType.description }}</p>
                  <p class="text-[11px] text-gray-400">
                    <span class="font-medium">Best for:</span> {{ campaignType.bestFor }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Campaign list for improvement - show when flowType is 'campaign_improvement' -->
        <div v-if="showCampaignList && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="space-y-2">
            <div
              v-for="campaign in userCampaigns"
              :key="campaign.id"
              @click="selectCampaignToImprove(campaign)"
              class="border-2 border-gray-100 hover:shadow-sm transition-all cursor-pointer"
              style="background-color: #FAFAFA; padding: 8px; border-radius: 8px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-center gap-3">
                <!-- Campaign image -->
                <div class="w-32 h-20 shrink-0 bg-gray-200" style="border-radius: 8px;"></div>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center gap-2 mb-1">
                    <h4 class="font-medium text-gray-800 text-[12px]">{{ campaign.name }}</h4>
                    <span
                      :class="[
                        'px-2 py-0.5 rounded-full text-[10px] font-medium',
                        campaign.status === 'critical' ? 'bg-red-100 text-red-600' :
                        campaign.status === 'needs_improvement' ? 'bg-yellow-100 text-yellow-700' :
                        'bg-green-100 text-green-600'
                      ]"
                    >
                      {{ campaign.status === 'critical' ? 'Needs attention' :
                         campaign.status === 'needs_improvement' ? 'Can improve' : 'Good' }}
                    </span>
                  </div>
                  <p class="text-[11px] text-gray-500 leading-relaxed">
                    {{ campaign.type }} · {{ campaign.impressions }} impressions ·
                    <span :class="campaign.submitRateNum < 5 ? 'font-medium' : ''" :style="campaign.submitRateNum < 5 ? 'color: #E4252D;' : ''">
                      {{ campaign.submitRate }}
                    </span> submit rate
                  </p>
                  <p class="text-[10px] text-gray-400 mt-0.5">
                    {{ campaign.suggestions.length }} improvement suggestion{{ campaign.suggestions.length > 1 ? 's' : '' }} available
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Suggestions for selected campaign -->
        <div v-if="selectedCampaign && !isTyping && !campaignCreationStarted" class="mb-4">
          <div class="space-y-2">
            <button
              v-for="suggestion in selectedCampaign.suggestions"
              :key="suggestion.tactic"
              @click="applySuggestion(suggestion)"
              class="block w-full border-2 border-gray-100 hover:shadow-sm transition-all text-left cursor-pointer"
              style="background-color: #FAFAFA; padding: 8px; border-radius: 8px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-center gap-3">
                <!-- Suggestion image -->
                <div class="w-32 h-20 shrink-0 bg-gray-200" style="border-radius: 8px;"></div>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center gap-2 mb-1">
                    <h4 class="font-medium text-gray-800 text-[12px]">{{ suggestion.tactic }}</h4>
                    <span class="px-2 py-0.5 rounded-full text-[10px] font-medium bg-green-100 text-green-600">
                      {{ suggestion.impact }}
                    </span>
                  </div>
                  <p class="text-[11px] text-gray-500 leading-relaxed">{{ suggestion.description }}</p>
                </div>
              </div>
            </button>
          </div>
        </div>

        <!-- Theme selection - show when flowType is 'theme' or after usecase selection -->
        <div v-if="showThemes && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="grid grid-cols-2 gap-2">
            <button
              v-for="theme in themeLibrary"
              :key="theme.name"
              @click="selectTheme(theme)"
              class="block w-full border-2 hover:shadow-md transition-all text-center cursor-pointer"
              :class="selectedThemeStyle?.name === theme.name ? 'border-gray-300' : 'border-gray-100'"
              :style="{
                backgroundColor: theme.bgColor,
                borderRadius: '10px',
                padding: '12px 14px'
              }"
            >
              <span class="text-[12px]" :style="{ color: theme.textColor, fontFamily: theme.fontFamily || 'inherit', fontWeight: theme.fontWeight || '500' }">{{ theme.name }}</span>
            </button>
          </div>
        </div>

        <!-- Template recommendations - show for usecase flow -->
        <div v-if="recommendedTemplates.length > 0 && !showThemes && !showCustomizationOptions && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="space-y-2">
            <button
              v-for="template in recommendedTemplates"
              :key="template.name"
              @click="selectTemplate(template)"
              class="block w-full border-2 border-gray-100 hover:shadow-sm transition-all group text-left cursor-pointer"
              style="background-color: #FAFAFA; padding: 8px; border-radius: 8px;"
              onmouseover="this.style.borderColor='#ED5A29'"
              onmouseout="this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-center gap-3">
                <div class="flex-1 min-w-0">
                  <h4 class="font-medium text-gray-800 text-[12px] mb-1">{{ template.name }}</h4>
                  <p class="text-[11px] text-gray-500 leading-relaxed">{{ template.description }}</p>
                </div>
              </div>
            </button>
          </div>
        </div>

        <!-- Customization options - show after theme selection -->
        <div v-if="showCustomizationOptions && messages.length >= 2 && !isTyping" class="mb-4">
          <div class="space-y-2">
            <button
              v-for="option in customizationOptions"
              :key="option.id"
              @click="applyCustomization(option)"
              class="block w-full border-2 hover:shadow-sm transition-all group text-left cursor-pointer"
              :class="appliedCustomizations.includes(option.id) ? 'border-green-400 bg-green-50' : 'border-gray-100'"
              style="padding: 12px 16px; border-radius: 8px;"
              :style="{ backgroundColor: appliedCustomizations.includes(option.id) ? '#f0fdf4' : '#FAFAFA' }"
              onmouseover="if(!this.classList.contains('border-green-400')) this.style.borderColor='#ED5A29'"
              onmouseout="if(!this.classList.contains('border-green-400')) this.style.borderColor='#F3F4F6'"
            >
              <div class="flex items-center gap-3">
                <div class="w-8 h-8 rounded-lg flex items-center justify-center shrink-0" :style="{ backgroundColor: appliedCustomizations.includes(option.id) ? '#dcfce7' : '#f3f4f6' }">
                  <i :class="['uil', option.icon]" :style="{ color: appliedCustomizations.includes(option.id) ? '#16a34a' : '#6b7280', fontSize: '16px' }"></i>
                </div>
                <span class="text-[13px] text-gray-700 flex-1">{{ option.label }}</span>
                <i v-if="appliedCustomizations.includes(option.id)" class="uil uil-check text-green-500" style="font-size: 18px;"></i>
              </div>
            </button>
          </div>
        </div>

        <!-- Typing indicator -->
        <div v-if="isTyping" class="flex justify-start">
          <div class="px-4 py-2.5 rounded-2xl rounded-bl-md" style="background-color: #FFF7F2;">
            <div class="flex gap-1">
              <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0ms;"></span>
              <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 150ms;"></span>
              <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 300ms;"></span>
            </div>
          </div>
        </div>

        <!-- Suggestion buttons -->
        <div v-if="currentSuggestions.length > 0 && !isTyping" class="flex flex-wrap gap-2 mt-3">
          <button
            v-for="suggestion in currentSuggestions"
            :key="suggestion"
            @click="selectSuggestion(suggestion)"
            class="px-3 py-1.5 rounded-full border text-[12px] text-gray-700 hover:border-orange-300 hover:bg-orange-50 transition-all"
            style="border-color: rgba(237, 90, 41, 0.3); background-color: rgba(237, 90, 41, 0.05);"
          >
            {{ suggestion }}
          </button>
        </div>
      </div>

      <!-- Input -->
      <div class="bg-white mt-auto pr-2">
        <div class="relative" style="height: 140px; border: 1px solid #D5D8DD; border-radius: 8px;">
          <textarea
            v-model="userInput"
            @keyup.enter.exact="sendMessage"
            placeholder="Ask OptiMonk..."
            class="w-full h-full px-4 py-3 pb-12 bg-white text-[13px] text-gray-700 placeholder-gray-400 outline-none transition-colors resize-none"
            style="border-radius: 8px; border: none;"
          ></textarea>
          <button
            @click="sendMessage"
            class="absolute flex items-center justify-center transition-colors"
            style="background-color: #ED5A29; border-radius: 4px; right: 8px; bottom: 8px; width: 28px; height: 28px;"
            onmouseover="this.style.backgroundColor='#d94f23'"
            onmouseout="this.style.backgroundColor='#ED5A29'"
          >
            <i class="uil uil-arrow-up text-white" style="font-size: 16px;"></i>
          </button>
        </div>
      </div>
    </div>
  </div>
</div>
</template>
