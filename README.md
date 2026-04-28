# repochat-sandbox changed by raprite

const [message, setMessage] = useState("")
    const [user, setUser] = useState<User | null>(null)
    const [loading, setLoading] = useState(true)
    const isSocialActionInProgress = useRef(false)
